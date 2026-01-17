# 🏥 Hospital Management System

This is a GUI-based Hospital Management System built using **Python** and **Tkinter**, with data stored and retrieved from a **MySQL** database. It allows you to manage patient records, prescriptions, and medical information efficiently.

---

## 📌 Features

- Add, update, and delete patient records.
- Generate and display prescriptions.
- Store medical and personal data (tablets, dosage, patient info, etc.).
- View all data in a tabular format with scrollable interface.
- Clean and organized Tkinter GUI.
- MySQL backend for persistent storage.

---

## 🛠 Technologies Used

- Python
- Tkinter (for GUI)
- MySQL (via `mysql.connector`)
- ttk (for styled widgets)

---

## 🧾 Requirements

Make sure you have the following installed:

- Python 3.x
- MySQL Server
- Python Libraries:
  ```bash
  pip install mysql-connector-python

## ⚙️ Setup Instructions

1.Clone or download the repository.

2.Create the MySQL database named aradhya and a table hospital_table with the following structure:


`CREATE DATABASE aradhya;`

`USE aradhya;`

`CREATE TABLE hospital_table (
    NameOfTablets VARCHAR(100),
    Ref VARCHAR(20) PRIMARY KEY,
    Dose VARCHAR(50),
    No_Of_Tablets VARCHAR(50),
    Lot VARCHAR(50),
    Issue_Date VARCHAR(50),
    Exp_Date VARCHAR(50),
    Daily_Date VARCHAR(50),
    StorageAdvice VARCHAR(100),
    NHSNumber VARCHAR(50),
    Patient_Name VARCHAR(100),
    DOB VARCHAR(50),
    Address VARCHAR(200)
);`


3.Update the database credentials in the script if necessary:


`conn = mysql.connector.connect(
    host="localhost",
    username="root",
    password="Aradhya@123",
    database="aradhya"
)`

4.Run the script:

`python hospital.py`

## 🤝 Contributing
Contributions, issues and feature requests are welcome!

## 📄 License
This project is for educational purposes. Feel free to modify and use it as needed.

