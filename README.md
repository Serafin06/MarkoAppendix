# MarkoAppendix

# Multi-Stack Application: Kotlin + Python + Flutter

## 📌 Overview
This project is a **multi-layered system** that combines:
- **Kotlin + Hibernate + Supabase (PostgreSQL)** → backend & database layer  
- **Python (Pandas, Matplotlib/Seaborn, Jupyter)** → data analysis & reporting  
- **Flutter (mobile/web/desktop)** → frontend interface for end-users  

The goal is to create a **flexible platform** for managing data (Kotlin backend), analyzing it (Python), and providing modern interfaces (Flutter).  

---

## 🏗 Architecture
```
          ┌───────────────────────┐
          │   Flutter Frontend    │  ← mobile / web / desktop
          └───────────▲───────────┘
                      │ API/REST/gRPC
          ┌───────────┴───────────┐
          │   Kotlin Backend      │  ← Hibernate + Supabase (PostgreSQL)
          │  (IntelliJ project)   │
          └───────────▲───────────┘
                      │
          ┌───────────┴───────────┐
          │    Database Layer     │  ← Supabase (managed Postgres)
          └───────────▲───────────┘
                      │
          ┌───────────┴───────────┐
          │   Python Analytics    │  ← Pandas, Matplotlib, Jupyter
          │   Reports & Exports   │
          └───────────────────────┘
```

---

## ⚙️ Tech Stack
- **Backend (Data Layer)**  
  - Kotlin  
  - Hibernate ORM  
  - Supabase (PostgreSQL)  
  - Alchemist (Kotlin DI framework)  

- **Analytics Layer**  
  - Python  
  - Pandas, NumPy  
  - Matplotlib / Seaborn  
  - Jupyter Notebooks  

- **Frontend**  
  - Flutter (cross-platform: Android, iOS, Web, Desktop)  

---

## 🚀 Getting Started

### 1. Kotlin Backend
1. Clone repository:
   ```bash
   git clone https://github.com/username/project-name.git
   cd project-name
   ```
2. Configure `hibernate.cfg.xml` to point to your **Supabase PostgreSQL** database.  
3. Run backend from IntelliJ (Gradle/Maven build).  

---

### 2. Python Analytics
1. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
2. Run Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
3. Import data from PostgreSQL and generate analysis/reports.  

---

### 3. Flutter Frontend
1. Install Flutter SDK → [Flutter installation guide](https://docs.flutter.dev/get-started/install)  
2. Run:
   ```bash
   flutter pub get
   flutter run
   ```
3. Connect to backend API (Kotlin layer).  

---

## 📊 Example Use Cases
- Manage structured data in Kotlin + Hibernate  
- Store data securely in **Supabase** (Postgres)  
- Perform **advanced analysis in Python** (Pandas, charts, reports)  
- Access results via **Flutter apps** (mobile/web/desktop)  

---

## 🔮 Future Improvements
- GraphQL layer for data access  
- CI/CD with GitHub Actions  
- Docker setup for local development  
- Interactive dashboards in Flutter  

---

## 👨‍💻 Author
Created by **Rafał Grabowski**  
🔗 [GitHub](https://github.com/Serafin06)

