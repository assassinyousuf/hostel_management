# 🏠 Hostel Management (Flutter)

A household/hostel management app to organize expenses and tasks among multiple roommates or hostel members.  
This app helps users track daily expenses, manage personal tasks, and fairly split shared costs using an equal-share settlement logic.

The project is an upgraded version of an earlier C-based CLI version and is now being developed as a modern Flutter mobile app with offline-first support.

---

## 📌 Project Name
**hostel_management**

---

## ✨ Key Highlights

- 👥 Admin & Member roles
- ✅ Per-member task tracking
- 💰 Expense entry & weekly/monthly tracking
- 🤝 Fair cost-splitting and settlements
- 🔢 View who owes and who gets paid
- 🌍 Bangla & English support
- 💾 Offline-first (local persistence)

---

## ✅ Current Features (MVP Scope)

| Category         | Features |
|------------------|----------|
| Authentication   | Admin + Member login |
| User Management  | Add/manage members in a hostel |
| Tasks            | Add, view, and complete tasks per member |
| Expenses         | Record expenses with category & date |
| Balances         | Auto-calculate total group spending |
| Settlements      | Equal-split logic, personal balance view |
| Storage          | Local data (Hive/Drift) offline-ready |

---

## 🚀 Upcoming Features (After MVP)

| Feature Group    | Planned Improvements |
|------------------|-----------------------|
| Analytics        | Charts for spending breakdown |
| Notifications    | Task reminders + recurring tasks |
| Attachments      | Upload receipt photos |
| Export           | CSV/PDF export & sharing |
| Roles V2         | Multiple admins, invite codes |
| Cloud Sync       | Firebase or Hasura integration |
| Security         | App PIN/biometric authentication |
| Appearance       | Themes + advanced accessibility |

---

## 🛠️ Tech Stack

| Layer            | Technology |
|------------------|------------|
| Framework        | Flutter |
| State Mgmt       | Riverpod |
| Routing          | go_router |
| Local DB         | Hive or Drift (final selection soon) |
| Intl/i18n        | `intl`, Flutter localizations |
| Export (future)  | csv/pdf |
| Cloud (future)   | Firebase |

---

## 🧩 Architecture Overview

