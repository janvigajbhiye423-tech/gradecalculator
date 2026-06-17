# 🎓 Grade Calculator using Streamlit

A simple Grade Calculator web application built using Python and Streamlit. This application allows users to enter marks for five subjects and calculates:

- Total Marks
- Percentage
- Grade
- Pass/Fail Status

---

## 📌 Features

✅ User-friendly interface

✅ Calculates Total Marks

✅ Calculates Percentage

✅ Assigns Grade Automatically

✅ Displays Pass/Fail Status

✅ Built using Python and Streamlit

---

## 🛠 Technologies Used

- Python
- Streamlit
- VS Code

---

## 📂 Project Structure

```text
Grade_Calculator/
│
├── grade_calculator.py
├── requirements.txt
├── screenshots/
│   ├── home.png
│   └── result.png
└── README.md
```

---

## 🚀 Installation and Setup

### Step 1: Clone Repository

```bash
git clone https://github.com/your-username/grade-calculator.git
```

### Step 2: Move to Project Directory

```bash
cd grade-calculator
```

### Step 3: Create Virtual Environment

```bash
python -m venv venv
```

### Step 4: Activate Virtual Environment

#### Windows

```bash
venv\Scripts\activate
```

#### Mac/Linux

```bash
source venv/bin/activate
```

### Step 5: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 6: Run Application

```bash
streamlit run grade_calculator.py
```

---

## 💻 Source Code

```python
import streamlit as st

st.set_page_config(
    page_title="Grade Calculator",
    page_icon="🎓",
    layout="centered"
)

st.title("🎓 Student Grade Calculator")

st.write("Enter marks for 5 subjects")

subject1 = st.number_input(
    "Subject 1 Marks",
    min_value=0,
    max_value=100
)

subject2 = st.number_input(
    "Subject 2 Marks",
    min_value=0,
    max_value=100
)

subject3 = st.number_input(
    "Subject 3 Marks",
    min_value=0,
    max_value=100
)

subject4 = st.number_input(
    "Subject 4 Marks",
    min_value=0,
    max_value=100
)

subject5 = st.number_input(
    "Subject 5 Marks",
    min_value=0,
    max_value=100
)

if st.button("Calculate Grade"):

    total = (
        subject1 +
        subject2 +
        subject3 +
        subject4 +
        subject5
    )

    percentage = total / 5

    if percentage >= 90:
        grade = "A+"
    elif percentage >= 80:
        grade = "A"
    elif percentage >= 70:
        grade = "B"
    elif percentage >= 60:
        grade = "C"
    elif percentage >= 50:
        grade = "D"
    else:
        grade = "F"

    st.subheader("Result")

    st.write(f"Total Marks: {total}")
    st.write(f"Percentage: {percentage:.2f}%")
    st.write(f"Grade: {grade}")

    if percentage >= 40:
        st.success("Pass")
    else:
        st.error("Fail")
```

---

## 📸 Screenshots

### Home Page

<img width="759" height="537" alt="Screenshot 2026-06-17 105753" src="https://github.com/user-attachments/assets/be719845-3eab-4b75-99da-c5e4e3165289" />

<img width="674" height="261" alt="Screenshot 2026-06-17 105847" src="https://github.com/user-attachments/assets/44e7e3b6-04db-4d43-ae35-df1d9117ced0" />



### Result Page

![Result Page](screenshots/result.png)

---

## 📋 Grade Criteria

| Percentage | Grade |
|------------|--------|
| 90 - 100 | A+ |
| 80 - 89 | A |
| 70 - 79 | B |
| 60 - 69 | C |
| 50 - 59 | D |
| Below 50 | F |

---

## 🌐 Deployment on Streamlit Cloud

### Step 1

Push your project to GitHub.

### Step 2

Visit:

https://share.streamlit.io

### Step 3

Login using GitHub account.

### Step 4

Click:

New App

### Step 5

Select:

- Repository Name
- Branch: main
- File: grade_calculator.py

### Step 6

Click:

Deploy

### Step 7

Wait for deployment.

Your application will get a public URL like:

```text
https://grade-calculator.streamlit.app
```

---

## requirements.txt

Create a file named:

```text
requirements.txt
```

Add:

```text
streamlit
```

---

## Future Enhancements

- Student Name Input
- GPA Calculator
- CGPA Calculator
- Download Result as PDF
- Save Results in CSV
- Multiple Students Record Management

---

## Author

Your Name

GitHub: https://github.com/your-username
