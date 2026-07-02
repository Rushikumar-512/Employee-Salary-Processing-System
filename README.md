# 💼 Employee Salary Processing System using n8n

## 📌 Overview

The Employee Salary Processing System is an automated data processing workflow built with n8n. It processes employee salary records, cleans and transforms the data, performs calculations, filters employees based on business rules, aggregates salary information, and stores the processed data for reporting and analysis.

This project demonstrates how to build efficient ETL (Extract, Transform, Load) workflows using n8n's core data processing nodes.

---

## 🚀 Features

- 📥 Employee Data Processing
- 🧹 Data Cleaning and Transformation
- 💰 Salary Calculations
- 📊 Bonus & Tax Processing
- 🔍 Employee Filtering
- 📋 Data Aggregation
- 🔄 Data Transformation
- 📈 Salary Reporting
- 📑 Google Sheets Integration

---

## 🛠️ Technologies Used

- n8n
- Edit Fields Node
- IF Node
- Aggregate Node
- Google Sheets
- Manual Trigger

---

## ⚙️ Workflow Architecture

```text
Manual Trigger
      │
      ▼
Employee Dataset
      │
      ▼
Edit Fields
      │
      ▼
IF (Business Rules)
      │
      ▼
Aggregate
      │
      ▼
Google Sheets
```

---

## 📥 Input Data

Example Employee Record

```json
{
  "Employee ID": "EMP001",
  "Employee Name": "John Doe",
  "Department": "Engineering",
  "Salary": 75000,
  "Bonus": 5000,
  "Tax": 8000
}
```

---

## ⚙️ Processing Performed

The workflow performs:

- Cleans unnecessary fields
- Formats employee records
- Applies business rules
- Processes salary information
- Filters records based on conditions
- Aggregates employee salary data
- Generates structured output
- Saves processed records into Google Sheets

---

## 📤 Output Example

```json
{
  "Employee Name": "John Doe",
  "Department": "Engineering",
  "Salary": 75000,
  "Tax": 8000,
  "Net Salary": 67000
}
```

---

## 📊 Google Sheets Stores

- Employee ID
- Employee Name
- Department
- Salary
- Tax
- Net Salary

---

## 📚 n8n Concepts Demonstrated

- Manual Trigger
- Edit Fields
- IF Node
- Aggregate Node
- Data Mapping
- Data Transformation
- Conditional Logic
- Google Sheets Integration

---

## 🎯 Learning Outcomes

This project demonstrates:

- ETL Workflow Design
- Data Cleaning
- Data Transformation
- Conditional Processing
- Aggregating Multiple Records
- Spreadsheet Automation
- Workflow Debugging
- Business Process Automation

---

## 📈 Future Improvements

- Automatic CSV Import
- Database Integration (MySQL/PostgreSQL)
- Monthly Payroll Reports
- Email Salary Reports
- PDF Payslip Generation
- HR Dashboard
- Employee Attendance Integration
- Payroll Approval Workflow

---

## 👨‍💻 Author

**Mekala Rushi Kumar**

AI Automation | n8n | Python | Machine Learning | Full Stack Development
