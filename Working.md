# 💰 SmartSpender

SmartSpender is a modern Full Stack Finance Management Web Application built using HTML, CSS, JavaScript, Node.js, Express.js, MySQL, and Chart.js.

It helps users track income, expenses, savings, budgets, and analytics with a beautiful responsive dashboard and AI-powered assistant.

---

# 🚀 Features

## 🔐 Authentication System
- User Registration
- User Login
- JWT Authentication
- Password Hashing using bcrypt
- Protected Dashboard
- Logout System

---

## 💳 Transaction Management
- Add Transactions
- Edit Transactions
- Delete Transactions
- Search Transactions
- Real-Time Updates

---

## 📊 Analytics Dashboard
- Total Balance
- Total Income
- Total Expense
- Total Savings
- Total Transactions

---

## 📈 Dynamic Charts
- Savings Trend Line Chart
- Expense Category Pie Chart
- Income vs Expense Bar Chart
- Performance Radar Chart

### Chart Filters
- Weekly
- Monthly
- Yearly

---

## 🎯 Budget System
- Monthly Budget
- Remaining Budget
- Budget Progress Bar
- Budget Exceeded Warnings

---

## 🤖 AI Finance Assistant
- Interactive Chatbot
- Smart Financial Replies
- Enter Key Support
- Dark/Light Mode Support

---

## 🌙 Theme System
- Dark Mode
- Light Mode
- Theme Persistence

---

## 📄 Export Reports
- Download PDF Reports
- Download CSV Reports

---

## 🔔 Notification System
- Success Notifications
- Error Notifications
- Warning Notifications
- Animated Toast Messages

---

## 📱 Responsive Design
- Mobile Responsive
- Tablet Responsive
- Responsive Sidebar
- Responsive Charts

---

# 🛠️ Technologies Used

## Frontend
- HTML5
- CSS3
- JavaScript
- Chart.js

## Backend
- Node.js
- Express.js

## Database
- MySQL
- Sequelize ORM

## Authentication
- JWT
- bcryptjs

## Other Libraries
- jsPDF
- dotenv
- cors

---

# 📂 Project Structure

```bash

SmartSpender/
│
├── frontend/
│   │
│   ├── auth.html
│   ├── dashboard.html
│   │
│   ├── css/
│   │   ├── auth.css
│   │   └── dashboard.css
│   │
│   ├── js/
│   │   ├── auth.js
│   │   └── dashboard.js
│   │
│   └── assets/
│
├── backend/
│   │
│   ├── server.js
│   ├── package.json
│   ├── .env
│   │
│   ├── config/
│   │   └── db.js
│   │
│   ├── models/
│   │   ├── User.js
│   │   └── Transaction.js
│   │
│   ├── controllers/
│   │   ├── authController.js
│   │   └── transactionController.js
│   │
│   ├── routes/
│   │   ├── authRoutes.js
│   │   └── transactionRoutes.js
│   │
│   ├── middleware/
│   │   └── authMiddleware.js
│   │
│   └── utils/
│       └── generateToken.js
│
└── README.md
