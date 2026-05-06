# 📧 Automated Bulk Email Sender with Templates

## 🚀 Project Overview
The Automated Bulk Email Sender is a Python-based CLI application that enables users to send personalized bulk emails using SMTP. It reads contacts from a CSV file, applies dynamic email templates, and sends customized emails automatically to multiple recipients while maintaining a complete email history.

---

## 🎯 Features
- 📩 Send bulk emails using SMTP (smtplib)
- 👥 Load contacts from CSV file
- 📝 Use reusable email templates
- ✨ Personalize emails using `{name}` and `{company}`
- 📊 Track email status (Sent / Failed)
- 📁 Save email history in JSON format
- 🖥 Menu-driven CLI interface
- ⚠️ Error handling for failed email attempts

---

## 🛠 Technologies Used
- Python 3
- SMTP (smtplib)
- CSV Module
- JSON Module
- File Handling
- Modular Programming

---

## 📁 Project Structure

Automated-Bulk-Email-Sender/
│
├── main.py
├── email_sender.py
├── contacts.py
├── template.py
├── utils.py
│
├── contacts.csv
├── history.json
│
└── templates/
    └── welcome.txt

---

## 📥 Installation & Setup

### 1️⃣ Clone the Repository
git clone https://github.com/your-username/email-sender.git
cd email-sender

### 2️⃣ Install Python
Make sure Python 3 is installed on your system.

### 3️⃣ Gmail SMTP Setup
- Enable 2-Step Verification in Gmail
- Generate App Password
- Use App Password in the program

---

## ▶️ How to Run

python main.py

---

## 🖥 Menu System
- Load Contacts  
- Choose Template  
- Send Email  
- View History  
- Exit  

---

## 📧 Working Flow
1. Load contacts from CSV  
2. Load email template  
3. Enter subject  
4. System personalizes emails  
5. Emails are sent via SMTP  
6. Status saved in history file  

---

## 📊 Sample Output

ali@gmail.com -> Sent  
ahmed@gmail.com -> Sent  
sara@gmail.com -> Sent  

---

## 🧠 Learning Outcomes
- SMTP email automation in Python  
- File handling (CSV & JSON)  
- Template-based email generation  
- Real-world automation workflow  
- Modular Python programming  

---

## ⚠️ Important Notes
- Use Gmail App Password, not normal password  
- Internet connection required  
- Emails may go to spam folder  

---

## 👨‍💻 Author
Engr. Hashir Ahmed Buriro  
Software Engineer | Python Developer  

---

## 📌 License
This project is for educational purposes only.
