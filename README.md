AASPASS – Attendance Management System

AASPASS is a modern, responsive, and interactive web-based attendance management system built using HTML, Tailwind CSS, and Vanilla JavaScript.
It provides teachers and administrators with an easy-to-use interface to view, manage, and modify attendance for different classes and dates.

🚀 Features
✔️ Dashboard Overview

View total students, present, absent, and overall attendance percentage.

Auto-generated student dataset for 30 days.

✔️ Class & Date Filters

Select any class (1st–12th) to view attendance.

Pick a specific date to load attendance for that day.

✔️ Interactive Attendance Table

Displays roll number, student name, class, and attendance status.

Clean, modern UI with dark and light modes.

✔️ Mark Attendance

Dedicated section for marking attendance.

Radio buttons for Present/Absent for each student.

Updates attendance data dynamically.

✔️ Dark / Light Mode

Fully supported theme switcher.

Saves user preference using localStorage.

🛠️ Tech Stack
Layer	Technology
UI Framework	Tailwind CSS
Frontend	HTML5, JavaScript
Styling	Tailwind + Custom Theme
Theme Persistence	Local Storage
Dataset	JavaScript-generated sample data
📁 Project Structure
/project-root
│── index.html          # Main Application
│── README.md           # Documentation
└── (no backend yet)


Note: The entire system currently uses an in-browser dataset generated using JavaScript. No backend or database has been integrated yet.

📌 How It Works
1️⃣ Dataset Generation

On every load, sample student data is generated for 30 previous days.

Each class contains 40 randomly named students.

Attendance is randomly marked as Present/Absent (85% present probability).

2️⃣ Filtering

When you select a class or date, the dashboard updates automatically.

Attendance summary cards refresh with new values.

3️⃣ Marking Attendance

Clicking Mark Attendance opens an editable table.

Once saved:

The dataset updates.

The dashboard refreshes.

The editable view hides.

🖥️ How to Run the Project

You only need a browser.

Option 1: Open Directly

Download or clone the project.

Open index.html in any modern browser.

Option 2: Use Live Server (Recommended)

If you’re using VS Code:

Install Live Server extension.

Right-click index.html → Open with Live Server.

🌙 Theme Toggle (Dark/Light Mode)

The system automatically:

Detects OS theme on first load.

Saves your preference in localStorage.

You can toggle theme anytime using the button in the sidebar.

🔮 Future Enhancements (Recommended)

You may enhance the project with:

🔗 Backend Integration

Connect to Firebase / MySQL / MongoDB for real attendance storage.

👤 Authentication

Login system for teachers/admins.

📊 Reports & Analytics

Monthly attendance graphs.

Student-specific attendance history.

⏳ Real-time Features

QR-based attendance marking.

RFID or face recognition integration.

🤝 Contributing

You’re welcome to improve or extend the project!
Feel free to fork and submit a pull request.

📜 License

This project is free to use and modify for educational or personal use.
