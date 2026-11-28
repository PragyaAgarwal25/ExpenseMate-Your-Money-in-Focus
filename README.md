# 💰 ExpenseMate

### Track Smarter. Save Better.

ExpenseMate is a full-stack personal finance management application designed to help users manage their money efficiently. It allows users to track income and expenses, manage monthly budgets, monitor savings goals, and analyze their spending habits through interactive dashboards.

The application features a modern interface with **Dark Mode and Light Mode** for a comfortable user experience.

## ✨ Features

### 🔐 User Authentication
- User registration and login.
- Secure password hashing.
- JWT-based authentication.
- Protected routes.

### 📊 Dashboard
- Overview of total income.
- Track total expenses.
- Calculate available balance.
- View recent transactions.
- Visual spending summaries.

### 💳 Transaction Management
- Add income and expense transactions.
- Edit existing transactions.
- Delete transactions.
- Organize transactions by category.

### 🎯 Budget Management
- Set monthly budgets for different categories.
- Track category-wise spending.
- View remaining budget.
- Monitor budget usage percentage.

### 💎 Savings Goals
- Create personal savings goals.
- Set target amounts.
- Update saved amounts.
- Monitor savings progress.

### 📈 Analytics
- Visual representation of income and expenses.
- Category-wise expense analysis.
- Monthly financial summaries.

### 🌙 Theme Customization
- Dark Mode.
- Light Mode.
- Theme preference persistence.
- Consistent theme across application pages.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend |
| Vite | Development server |
| Node.js | Backend runtime |
| Express.js | Backend framework |
| MongoDB Atlas | Cloud database |
| Mongoose | Database modelling |
| JWT | Authentication |
| bcrypt | Password security |
| CSS | Styling and responsive UI |

## 📁 Project Structure

```text
ExpenseMate/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── ...
│   └── package.json
│
├── backend/
│   ├── config/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── server.js
│   └── package.json
│
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### Prerequisites

Make sure you have installed:
- Node.js
- npm
- MongoDB Atlas account
- Git

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd ExpenseMate
```

### 2. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file inside the backend folder:

```env
PORT=5000
MONGODB_URI=your_mongodb_atlas_connection_string
JWT_SECRET=your_secret_key
CLIENT_URL=http://localhost:5173
```

Start the backend:

```bash
npm run dev
```

Backend URL: `http://localhost:5000`

### 3. Frontend Setup

Open a new terminal in the project root:

```bash
cd frontend
npm install
npm run dev
```

Open the application in your browser:

`http://localhost:5173`

## 🗄️ Database Collections

ExpenseMate uses MongoDB Atlas for cloud-based data storage.

| Collection | Description |
|---|---|
| users | User account information |
| transactions | Income and expense records |
| budgets | Monthly category budgets |
| savingsgoals | Savings targets and progress |

## 🔒 Security

- Passwords are hashed before storage.
- JWT-based authentication.
- Protected API routes.
- Sensitive credentials stored in environment variables.

**Never upload `.env` files or database credentials to GitHub.**

## 🚀 Future Enhancements

- Export financial reports to PDF and Excel.
- Recurring transaction management.
- Advanced transaction filtering.
- Smart spending insights.
- Budget notifications.

## 👩‍💻 Project Information

| Detail | Description |
|---|---|
| Project Name | ExpenseMate |
| Project Type | Full-Stack Web Application |
| Domain | Personal Finance Management |
| Architecture | MERN Stack |
| Database | MongoDB Atlas |

## ❤️ Author

Developed as a full-stack web development project.

---

**ExpenseMate – Track Smarter. Save Better.**