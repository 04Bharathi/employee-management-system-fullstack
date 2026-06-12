# Employee Management System

A modern full-stack Employee Management System built to simplify employee, department, salary, and leave management through a secure, role-based web application.

## 🚀 Features

- Secure JWT Authentication
- Role-Based Access Control (Admin & Employee)
- Employee Management (Add, Update, Delete, View)
- Department Management
- Leave Request & Approval System
- Salary Management
- Employee Profile Management
- Dashboard with Statistics
- Protected Routes
- Responsive UI
- RESTful API Integration

- To Login use: email: "zenitsu@gmail.com" passsword: "admin"
- To Login as employee create an employee in admin dashboard and then login as employee.

---

## 🛠️ Tech Stack

### Frontend
- React.js
- React Router DOM
- Tailwind CSS
- Axios
- React Data Table Component
- React Icons

### Backend
- Node.js
- Express.js
- JWT Authentication
- bcrypt
- Multer
- CORS
- dotenv

### Database
- SQLite

---

## 📂 Project Structure

```
Employee-Management-System
│
├── frontend
│   ├── src
│   ├── public
│   ├── package.json
│   └── ...
│
├── server
│   ├── routes
│   ├── controllers
│   ├── middleware
│   ├── models
│   ├── uploads
│   ├── db
│   └── ...
│
└── README.md
```

---

## 🔐 User Roles

### Admin
- Login securely
- Manage employees
- Manage departments
- Manage salaries
- Approve or reject leave requests
- View dashboard analytics

### Employee
- Login securely
- View personal profile
- Update profile
- Apply for leave
- View salary details

---

## ⚙️ Installation

### Clone the repository

```bash
git clone https://github.com/your-username/employee-management-system.git
```

### Navigate into the project

```bash
cd employee-management-system
```

---

## Install Frontend

```bash
cd frontend
npm install
npm run dev
```

Runs on:

```
http://localhost:5173
```

---

## Install Backend

```bash
cd server
npm install
npm start
```

Runs on:

```
http://localhost:5000
```

---

## Environment Variables

Create a `.env` file inside the **server** folder.

Example:

```env
JWT_SECRET=your_secret_key
PORT=5000
FRONTEND_URL=http://localhost:5173
```

---

## Screenshots

You can add screenshots of:

- Login Page
- Admin Dashboard
- Employee Dashboard
- Department Management
- Employee Management
- Salary Module
- Leave Management

---

## Future Improvements

- Email Notifications
- Attendance Management
- Payroll Reports
- Performance Tracking
- Dark Mode
- Export Reports (PDF/Excel)

---

## Author

**Bharathi G**

Full Stack Developer

---

## License

This project is developed for learning, portfolio, and educational purposes.
