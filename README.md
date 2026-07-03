# 🎓 Student Fees Management System

A simple **Student Fees Management System** developed using **Python**, **Tkinter**, and **MySQL**. This project was created for practicing Python GUI development and learning how to connect Python applications with a MySQL database.

---

## 📖 About the Project

The Student Fees Management System helps manage student fee records through an easy-to-use graphical interface. Users can add, update, delete, search, and view student information while automatically calculating the remaining fee balance.

This project is intended for **learning purposes** and demonstrates CRUD (Create, Read, Update, Delete) operations using Python and MySQL.

---

## ✨ Features

- ➕ Add new student records
- 📝 Update existing student details
- ❌ Delete student records
- 🔍 Search students by Name or Roll Number
- 📋 Display all student records in a table
- 💰 Automatic balance fee calculation
- 📞 Store contact information
- 🏠 Store student address
- 🗄️ MySQL database integration
- 🖥️ Simple and beginner-friendly Tkinter GUI

---

## 🛠️ Technologies Used

- Python 3
- Tkinter
- MySQL
- mysql-connector-python

---

## 📂 Project Structure

```
Student_Fees_Management_System/
│
├── student_fees_manag.py       # Main Python application
├── stud_fees_database.sql      # MySQL Database Script
└── README.md                   # Project Documentation
```

---

## 🗄️ Database

The project uses a MySQL database named:

```
student_fees_db
```

Import the provided SQL file before running the application.

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/student-fees-management-system.git
```

### 2. Navigate into the project folder

```bash
cd student-fees-management-system
```

### 3. Install the required package

```bash
pip install mysql-connector-python
```

### 4. Import the database

Open MySQL and import:

```
stud_fees_database.sql
```

### 5. Update database credentials

Open `student_fees_manag.py` and modify:

```python
DB_CONFIG = {
    "host": "localhost",
    "user": "your_username",
    "password": "your_password",
    "database": "student_fees_db"
}
```

### 6. Run the application

```bash
python student_fees_manag.py
```

---

## 🖥️ Application Functions

- Add Student
- Update Student
- Delete Student
- Search Student
- View All Students
- Automatic Fee Balance Calculation

---

## 📚 Learning Objectives

This project helped in understanding:

- Python GUI development using Tkinter
- MySQL database connectivity
- CRUD operations
- Form validation
- Event handling
- Table management with Treeview
- Database-driven desktop applications

---

## 🚀 Future Improvements

- User Login System
- Receipt Generation
- PDF Report Export
- Fee Payment History
- Student Photo Support
- Dashboard with Statistics
- Backup & Restore Database
- Email/SMS Notifications

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome.

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push the branch
5. Open a Pull Request

---

## 📄 License

This project is created for educational and practice purposes.

You are free to use, modify, and improve it for learning.

---

## 👨‍💻 Author

**Rahul Kulkarni**

GitHub: https://github.com/GamecraftRahul

---

### ⭐ If you found this project useful, don't forget to star the repository!
