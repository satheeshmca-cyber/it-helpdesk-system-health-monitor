import datetime
import json
import os
import platform
import shutil
import sqlite3
import tkinter as tk
from tkinter import messagebox, scrolledtext, ttk

try:
    import psutil  # type: ignore
    HAS_PSUTIL = True
except ImportError:
    HAS_PSUTIL = False


DB_FILE = "helpdesk_monitor.db"
LOG_FILE = "system_health.log"


class DatabaseManager:
    def __init__(self, db_path: str):
        self.db_path = db_path
        self._init_db()

    def _connect(self):
        return sqlite3.connect(self.db_path)

    def _init_db(self):
        with self._connect() as conn:
            conn.execute(
                """
                CREATE TABLE IF NOT EXISTS tickets (
                    id INTEGER PRIMARY KEY AUTOINCREMENT,
                    title TEXT NOT NULL,
                    requester TEXT NOT NULL,
                    priority TEXT NOT NULL,
                    status TEXT NOT NULL,
                    description TEXT NOT NULL,
                    created_at TEXT NOT NULL,
                    updated_at TEXT NOT NULL
                )
                """
            )
            conn.commit()

    def create_ticket(self, title: str, requester: str, priority: str, description: str) -> int:
        now = datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        with self._connect() as conn:
            cur = conn.execute(
                """
                INSERT INTO tickets (title, requester, priority, status, description, created_at, updated_at)
                VALUES (?, ?, ?, 'Open', ?, ?, ?)
                """,
                (title, requester, priority, description, now, now),
            )
            conn.commit()
            return cur.lastrowid

    def list_tickets(self, status_filter: str = "All", search_query: str = ""):
        query = "SELECT id, title, requester, priority, status, description, created_at, updated_at FROM tickets WHERE 1=1"
        params = []

        if status_filter and status_filter != "All":
            query += " AND status = ?"
            params.append(status_filter)

        if search_query.strip():
            like = f"%{search_query.strip()}%"
            query += " AND (title LIKE ? OR requester LIKE ? OR description LIKE ?)"
            params.extend([like, like, like])

        query += " ORDER BY id DESC"

        with self._connect() as conn:
            return conn.execute(query, params).fetchall()

    def update_status(self, ticket_id: int, new_status: str):
        now = datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        with self._connect() as conn:
            conn.execute(
                "UPDATE tickets SET status = ?, updated_at = ? WHERE id = ?",
                (new_status, now, ticket_id),
            )
            conn.commit()

    def delete_ticket(self, ticket_id: int):
        with self._connect() as conn:
            conn.execute("DELETE FROM tickets WHERE id = ?", (ticket_id,))
            conn.commit()


class SystemHealthChecker:
    @staticmethod
    def collect_metrics() -> dict:
        timestamp = datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        metrics = {
            "timestamp": timestamp,
            "os": f"{platform.system()} {platform.release()} ({platform.machine()})",
            "python_version": platform.python_version(),
            "cpu_percent": None,
            "ram_percent": None,
            "ram_used_gb": None,
            "ram_total_gb": None,
            "disk_percent": None,
            "disk_free_gb": None,
            "disk_total_gb": None,
            "load_avg": None,
            "warnings": [],
        }

        # Disk check (works everywhere via shutil)
        total, used, free = shutil.disk_usage(os.path.abspath(os.sep))
        disk_pct = round((used / total) * 100, 1) if total else 0.0
        metrics["disk_percent"] = disk_pct
        metrics["disk_free_gb"] = round(free / (1024**3), 2)
        metrics["disk_total_gb"] = round(total / (1024**3), 2)
        if disk_pct >= 90:
            metrics["warnings"].append(f"High disk usage: {disk_pct}%")

        # Load average (Unix/macOS)
        if hasattr(os, "getloadavg"):
            try:
                load1, load5, load15 = os.getloadavg()
                metrics["load_avg"] = f"{load1:.2f}, {load5:.2f}, {load15:.2f}"
            except OSError:
                metrics["load_avg"] = "Unavailable"
        else:
            metrics["load_avg"] = "N/A on Windows"

        if HAS_PSUTIL:
            cpu_pct = round(psutil.cpu_percent(interval=0.2), 1)
            mem = psutil.virtual_memory()
            ram_pct = round(mem.percent, 1)
            metrics["cpu_percent"] = cpu_pct
            metrics["ram_percent"] = ram_pct
            metrics["ram_used_gb"] = round(mem.used / (1024**3), 2)
            metrics["ram_total_gb"] = round(mem.total / (1024**3), 2)

            if cpu_pct >= 85:
                metrics["warnings"].append(f"High CPU usage: {cpu_pct}%")
            if ram_pct >= 85:
                metrics["warnings"].append(f"High RAM usage: {ram_pct}%")
        else:
            # Fallback when psutil isn't installed
            metrics["cpu_percent"] = "Install 'psutil' for live %"
            metrics["ram_percent"] = "Install 'psutil' for live %"

        return metrics

    @staticmethod
    def append_log(metrics: dict, log_path: str = LOG_FILE):
        with open(log_path, "a", encoding="utf-8") as f:
            f.write(json.dumps(metrics) + "\n")


class HelpdeskHealthApp:
    def __init__(self, root: tk.Tk):
        self.root = root
        self.root.title("IT Helpdesk Ticketing & System Health Monitor")
        self.root.geometry("1040x680")
        self.root.minsize(900, 580)

        self.db = DatabaseManager(DB_FILE)
        self.auto_refresh_id = None
        self.selected_ticket_id = None

        self._build_ui()
        self.refresh_tickets()
        self.run_health_check(log_entry=True)
        self._schedule_auto_refresh()

    def _build_ui(self):
        notebook = ttk.Notebook(self.root)
        notebook.pack(fill=tk.BOTH, expand=True, padx=10, pady=10)

        self.tickets_tab = ttk.Frame(notebook)
        self.health_tab = ttk.Frame(notebook)

        notebook.add(self.tickets_tab, text="  Helpdesk Tickets  ")
        notebook.add(self.health_tab, text="  System Health Monitor  ")

        self._build_tickets_tab()
        self._build_health_tab()

    # ---------------- TICKETS TAB ----------------
    def _build_tickets_tab(self):
        main_pane = ttk.PanedWindow(self.tickets_tab, orient=tk.HORIZONTAL)
        main_pane.pack(fill=tk.BOTH, expand=True, padx=6, pady=6)

        # Left: New Ticket Form
        form_frame = ttk.LabelFrame(main_pane, text="Create New Ticket", padding=12)
        main_pane.add(form_frame, weight=1)

        ttk.Label(form_frame, text="Issue Title *").pack(anchor=tk.W)
        self.title_var = tk.StringVar()
        ttk.Entry(form_frame, textvariable=self.title_var).pack(fill=tk.X, pady=(2, 10))

        ttk.Label(form_frame, text="Requester Name / Email *").pack(anchor=tk.W)
        self.requester_var = tk.StringVar()
        ttk.Entry(form_frame, textvariable=self.requester_var).pack(fill=tk.X, pady=(2, 10))

        ttk.Label(form_frame, text="Priority").pack(anchor=tk.W)
        self.priority_var = tk.StringVar(value="Medium")
        ttk.Combobox(
            form_frame,
            textvariable=self.priority_var,
            values=["Low", "Medium", "High", "Critical"],
            state="readonly",
        ).pack(fill=tk.X, pady=(2, 10))

        ttk.Label(form_frame, text="Description *").pack(anchor=tk.W)
        self.desc_text = tk.Text(form_frame, height=8, wrap=tk.WORD)
        self.desc_text.pack(fill=tk.BOTH, expand=True, pady=(2, 12))

        ttk.Button(form_frame, text="Submit Ticket", command=self.submit_ticket).pack(fill=tk.X)

        # Right: Ticket Queue + Details
        right_frame = ttk.Frame(main_pane)
        main_pane.add(right_frame, weight=3)

        filter_bar = ttk.Frame(right_frame)
        filter_bar.pack(fill=tk.X, pady=(0, 8))

        ttk.Label(filter_bar, text="Status:").pack(side=tk.LEFT)
        self.filter_status_var = tk.StringVar(value="All")
        status_combo = ttk.Combobox(
            filter_bar,
            textvariable=self.filter_status_var,
            values=["All", "Open", "In Progress", "Resolved", "Closed"],
            state="readonly",
            width=14,
        )
        status_combo.pack(side=tk.LEFT, padx=(4, 12))
        status_combo.bind("<<ComboboxSelected>>", lambda _e: self.refresh_tickets())

        ttk.Label(filter_bar, text="Search:").pack(side=tk.LEFT)
        self.search_var = tk.StringVar()
        search_entry = ttk.Entry(filter_bar, textvariable=self.search_var, width=24)
        search_entry.pack(side=tk.LEFT, padx=(4, 6))
        search_entry.bind("<Return>", lambda _e: self.refresh_tickets())

        ttk.Button(filter_bar, text="Apply", command=self.refresh_tickets).pack(side=tk.LEFT)
        ttk.Button(filter_bar, text="Reset", command=self.reset_filters).pack(side=tk.LEFT, padx=(4, 0))

        # Treeview
        columns = ("id", "title", "requester", "priority", "status", "updated")
        self.tree = ttk.Treeview(right_frame, columns=columns, show="headings", height=12)
        self.tree.heading("id", text="ID")
        self.tree.heading("title", text="Title")
        self.tree.heading("requester", text="Requester")
        self.tree.heading("priority", text="Priority")
        self.tree.heading("status", text="Status")
        self.tree.heading("updated", text="Updated")

        self.tree.column("id", width=45, anchor=tk.CENTER)
        self.tree.column("title", width=220)
        self.tree.column("requester", width=150)
        self.tree.column("priority", width=80, anchor=tk.CENTER)
        self.tree.column("status", width=95, anchor=tk.CENTER)
        self.tree.column("updated", width=130, anchor=tk.CENTER)

        self.tree.pack(fill=tk.BOTH, expand=True)
        self.tree.bind("<<TreeviewSelect>>", self.on_ticket_select)

        # Selected Ticket Controls & Description
        detail_frame = ttk.LabelFrame(right_frame, text="Ticket Details & Actions", padding=10)
        detail_frame.pack(fill=tk.BOTH, expand=True, pady=(8, 0))

        action_row = ttk.Frame(detail_frame)
        action_row.pack(fill=tk.X, pady=(0, 6))

        ttk.Label(action_row, text="Update Status:").pack(side=tk.LEFT)
        self.detail_status_var = tk.StringVar(value="Open")
        ttk.Combobox(
            action_row,
            textvariable=self.detail_status_var,
            values=["Open", "In Progress", "Resolved", "Closed"],
            state="readonly",
            width=15,
        ).pack(side=tk.LEFT, padx=(4, 8))

        ttk.Button(action_row, text="Save Status", command=self.update_selected_status).pack(side=tk.LEFT)
        ttk.Button(action_row, text="Delete Ticket", command=self.delete_selected_ticket).pack(side=tk.RIGHT)

        self.detail_text = scrolledtext.ScrolledText(detail_frame, height=5, wrap=tk.WORD, state=tk.DISABLED)
        self.detail_text.pack(fill=tk.BOTH, expand=True)

    def submit_ticket(self):
        title = self.title_var.get().strip()
        requester = self.requester_var.get().strip()
        priority = self.priority_var.get().strip()
        description = self.desc_text.get("1.0", tk.END).strip()

        if not title or not requester or not description:
            messagebox.showwarning("Missing Fields", "Please fill in Title, Requester, and Description.")
            return

        ticket_id = self.db.create_ticket(title, requester, priority, description)
        self.title_var.set("")
        self.requester_var.set("")
        self.desc_text.delete("1.0", tk.END)
        self.refresh_tickets()
        messagebox.showinfo("Ticket Created", f"Ticket #{ticket_id} has been logged.")

    def reset_filters(self):
        self.filter_status_var.set("All")
        self.search_var.set("")
        self.refresh_tickets()

    def refresh_tickets(self):
        for row in self.tree.get_children():
            self.tree.delete(row)

        rows = self.db.list_tickets(self.filter_status_var.get(), self.search_var.get())
        self._ticket_cache = {}
        for r in rows:
            tid, title, requester, priority, status, desc, created, updated = r
            self._ticket_cache[str(tid)] = r
            self.tree.insert("", tk.END, iid=str(tid), values=(tid, title, requester, priority, status, updated))

    def on_ticket_select(self, _event):
        selected = self.tree.selection()
        if not selected:
            return
        tid = selected[0]
        record = self._ticket_cache.get(tid)
        if not record:
            return

        _, title, requester, priority, status, desc, created, updated = record
        self.selected_ticket_id = int(tid)
        self.detail_status_var.set(status)

        info = (
            f"Ticket #{tid} | Priority: {priority} | Status: {status}\n"
            f"Requester: {requester} | Created: {created} | Updated: {updated}\n"
            f"{'-' * 60}\n"
            f"{desc}"
        )
        self.detail_text.configure(state=tk.NORMAL)
        self.detail_text.delete("1.0", tk.END)
        self.detail_text.insert(tk.END, info)
        self.detail_text.configure(state=tk.DISABLED)

    def update_selected_status(self):
        if not self.selected_ticket_id:
            messagebox.showinfo("No Selection", "Select a ticket from the table first.")
            return
        self.db.update_status(self.selected_ticket_id, self.detail_status_var.get())
        self.refresh_tickets()
        if str(self.selected_ticket_id) in self._ticket_cache:
            self.tree.selection_set(str(self.selected_ticket_id))
            self.on_ticket_select(None)

    def delete_selected_ticket(self):
        if not self.selected_ticket_id:
            messagebox.showinfo("No Selection", "Select a ticket from the table first.")
            return
        if messagebox.askyesno("Confirm Delete", f"Delete Ticket #{self.selected_ticket_id}?"):
            self.db.delete_ticket(self.selected_ticket_id)
            self.selected_ticket_id = None
            self.detail_text.configure(state=tk.NORMAL)
            self.detail_text.delete("1.0", tk.END)
            self.detail_text.configure(state=tk.DISABLED)
            self.refresh_tickets()

    # ---------------- SYSTEM HEALTH TAB ----------------
    def _build_health_tab(self):
        top_bar = ttk.Frame(self.health_tab, padding=10)
        top_bar.pack(fill=tk.X)

        ttk.Button(
            top_bar,
            text="Check Now & Log",
            command=lambda: self.run_health_check(log_entry=True),
        ).pack(side=tk.LEFT)

        self.auto_var = tk.BooleanVar(value=True)
        ttk.Checkbutton(
            top_bar,
            text="Auto-refresh every 5 seconds",
            variable=self.auto_var,
        ).pack(side=tk.LEFT, padx=(14, 0))

        psutil_note = "psutil active (live CPU & RAM)" if HAS_PSUTIL else "psutil not installed (using fallback)"
        ttk.Label(top_bar, text=psutil_note).pack(side=tk.RIGHT)

        cards_frame = ttk.LabelFrame(self.health_tab, text="Current Host Metrics", padding=12)
        cards_frame.pack(fill=tk.X, padx=10, pady=(0, 10))

        self.metric_labels = {}
        fields = [
            ("os", "Operating System"),
            ("python_version", "Python Version"),
            ("cpu_percent", "CPU Usage"),
            ("ram_summary", "Memory (RAM)"),
            ("disk_summary", "Root Disk"),
            ("load_avg", "Load Average (1m, 5m, 15m)"),
            ("timestamp", "Last Checked"),
            ("alerts", "Health Status"),
        ]

        for idx, (key, label_text) in enumerate(fields):
            row, col = divmod(idx, 2)
            cell = ttk.Frame(cards_frame, padding=6)
            cell.grid(row=row, column=col, sticky=tk.W, padx=10, pady=2)
            ttk.Label(cell, text=f"{label_text}: ", font=("TkDefaultFont", 9, "bold")).pack(side=tk.LEFT)
            val_lbl = ttk.Label(cell, text="—")
            val_lbl.pack(side=tk.LEFT)
            self.metric_labels[key] = val_lbl

        log_frame = ttk.LabelFrame(self.health_tab, text=f"Health Log Preview ({LOG_FILE})", padding=10)
        log_frame.pack(fill=tk.BOTH, expand=True, padx=10, pady=(0, 10))

        self.log_output = scrolledtext.ScrolledText(log_frame, height=14, wrap=tk.NONE, state=tk.DISABLED)
        self.log_output.pack(fill=tk.BOTH, expand=True)

    def run_health_check(self, log_entry: bool = False):
        m = SystemHealthChecker.collect_metrics()
        if log_entry:
            SystemHealthChecker.append_log(m, LOG_FILE)

        self.metric_labels["os"].config(text=m["os"])
        self.metric_labels["python_version"].config(text=m["python_version"])
        self.metric_labels["timestamp"].config(text=m["timestamp"])
        self.metric_labels["load_avg"].config(text=str(m["load_avg"]))

        if isinstance(m["cpu_percent"], (int, float)):
            self.metric_labels["cpu_percent"].config(text=f"{m['cpu_percent']}%")
        else:
            self.metric_labels["cpu_percent"].config(text=str(m["cpu_percent"]))

        if isinstance(m["ram_percent"], (int, float)):
            self.metric_labels["ram_summary"].config(
                text=f"{m['ram_used_gb']} / {m['ram_total_gb']} GB ({m['ram_percent']}%)"
            )
        else:
            self.metric_labels["ram_summary"].config(text=str(m["ram_percent"]))

        self.metric_labels["disk_summary"].config(
            text=f"{m['disk_free_gb']} GB free of {m['disk_total_gb']} GB ({m['disk_percent']}% used)"
        )

        if m["warnings"]:
            self.metric_labels["alerts"].config(text="WARNING: " + "; ".join(m["warnings"]))
        else:
            self.metric_labels["alerts"].config(text="OK (No threshold warnings)")

        self._refresh_log_viewer()

    def _refresh_log_viewer(self):
        lines = []
        if os.path.exists(LOG_FILE):
            with open(LOG_FILE, "r", encoding="utf-8") as f:
                lines = f.readlines()[-50:]

        self.log_output.configure(state=tk.NORMAL)
        self.log_output.delete("1.0", tk.END)
        for line in reversed(lines):
            self.log_output.insert(tk.END, line)
        self.log_output.configure(state=tk.DISABLED)

    def _schedule_auto_refresh(self):
        if self.auto_var.get():
            self.run_health_check(log_entry=False)
        self.auto_refresh_id = self.root.after(5000, self._schedule_auto_refresh)


def main():
    root = tk.Tk()
    app = HelpdeskHealthApp(root)
    root.mainloop()


if __name__ == "__main__":
    main()
