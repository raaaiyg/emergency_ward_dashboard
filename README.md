# 🚑 Emergency Ward Dashboard

A modern, interactive **Emergency Department (ED) Operations Dashboard** designed to monitor patient flow, staffing, and critical hospital metrics in real-time.

Built using **vanilla HTML, CSS, JavaScript, and Chart.js** — no frameworks or build tools required.

---

## 🌐 Live Demo
https://raaaiyg.github.io/emergency_ward_dashboard/
---

## ✨ Features

### 🖥️ Multi-Screen Dashboard
- **Overview** — Key KPIs & performance snapshot  
- **Patient Flow** — Track arrivals, triage, and treatment  
- **Staffing & Beds** — Resource availability and allocation  
- **Incident Command** — Emergency handling insights  

### ⚡ Real-Time Interaction
- Filter by:
  - Zone
  - Acuity level
  - Arrival mode
- Instant search functionality  
- Dynamic updates across all panels  

### 📊 Smart Metrics
Automatically calculated:
- Patient turnaround time  
- Door-to-triage time  
- Door-to-clinician time  
- Bed turnaround time  
- Breach rates  

### 📁 Data Export
- Export filtered data as **CSV** for reporting and analysis  

### 📱 Responsive Design
- Works seamlessly across **desktop, tablet, and mobile devices**

---

## 🚀 Quick Start

### Option 1: Run Locally
1. Download or clone the repository  
2. Open `index.html` in your browser  

### Option 2: Deploy on GitHub Pages
1. Push project to GitHub  
2. Go to **Settings → Pages**  
3. Select the **main branch**  
4. Access your live dashboard  

---

## 📂 Project Structure


emergency-ward-dashboard/
│
├── index.html # Main dashboard UI
├── styles.css # Styling and layout
├── app.js # Core logic and data handling
└── README.md # Documentation


---

## ⚙️ Customization

You can easily adapt the dashboard to your own data:

- Open `app.js`
- Modify the `demoData` object  
- Use **ISO date format**:


YYYY-MM-DDTHH:MM:SS
Example: 2026-03-18T09:20:00


---

## 📐 Key Formulas Used


Patient Turnaround Time = departureAt − arrivalAt
Door to Triage Time = triageAt − arrivalAt
Door to Clinician Time = clinicianAt − arrivalAt
Bed Turnaround Time = readyAt − vacatedAt


---

## 🛠️ Tech Stack

- HTML5  
- CSS3  
- JavaScript (Vanilla)  
- Chart.js  

---

## 🎯 Use Cases

- Hospital emergency departments  
- Healthcare analytics demos  
- Academic projects  
- Operational dashboards  

---

## 📜 License

This project is licensed under the **MIT License** — free to use, modify, and distribute.

---

## 💡 Future Improvements (Optional)

- Live API integration  
- Role-based access control  
- Alerts & notifications  
- Dark mode support  
