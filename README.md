# Smart Hostel Room & Bed Allocation System (HMS)

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/dhruv2201p/SMART-HOSTEL-ROOM-BED-ALLOCATION-SYSTEM)

A modern, full-featured web application for managing hostel room and bed allocations, student records, and occupancy analytics.

Built with Python and Streamlit.

---

## 🚀 Features

- **🏠 Live Room & Bed Map**: Real-time visual cards for all hostel rooms and bed statuses (`Full`, `Vacant`, `Partial`).
- **➕ Student Registration**: Easy registration form with validation and optional instant room allotment.
- **🛏️ Allocation Hub**: Seamless matching of unallocated students to vacant beds.
- **👥 Student Roster**: Complete searchable student directory with CSV export.
- **🚪 Bed Vacating**: One-click student checkout and bed release.
- **🔍 Digital Resident Pass**: Instant student lookup with printable verified digital ID badge.
- **📈 Capacity Analytics**: Altair visual charts of occupancy and department distribution.

---

## 🛠️ Local Development

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

2. Run the application:
   ```bash
   streamlit run frontend.py
   ```

---

## ☁️ Deployment on Streamlit Community Cloud

This repository is pre-configured for **Streamlit Community Cloud** (`share.streamlit.io`) using `requirements.txt` and `.streamlit/config.toml`.

1. Push this repository to GitHub.
2. Go to [share.streamlit.io](https://share.streamlit.io) and sign in with **GitHub**.
3. Click **Create app** > **Deploy a public app from GitHub**.
4. Select your repository (`dhruv2201p/SMART-HOSTEL-ROOM-BED-ALLOCATION-SYSTEM`), branch `main`, and main file path `frontend.py`.
5. Click **Deploy**.
