📧 Automated Bulk Email Sender with Templates
🚀 Project Overview

The Automated Bulk Email Sender is a Python-based CLI application that allows users to send personalized bulk emails using SMTP. It reads contacts from a CSV file, applies dynamic templates, and sends customized emails to multiple recipients automatically while maintaining a complete delivery history.

🎯 Features
📩 Send bulk emails using SMTP (smtplib)
👥 Load contacts from CSV file
📝 Use reusable email templates
✨ Personalize emails using {name}, {company}
📊 Track email status (Sent / Failed)
📁 Save email history in JSON format
🖥 Menu-driven CLI interface
⚠️ Error handling for failed email attempts
🛠 Technologies Used
Python 3
SMTP (smtplib)
CSV Module
JSON Module
File Handling
OOP & Modular Programming
📁 Project Structure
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
📥 Installation & Setup
1️⃣ Clone Repository
git clone https://github.com/your-username/email-sender.git
cd email-sender
2️⃣ Install Python

Make sure Python 3 is installed.

3️⃣ Enable Gmail SMTP
Enable 2-Step Verification
Generate App Password
▶️ How to Run
python main.py
🖥 Menu Options
Load Contacts
Choose Template
Send Email
View History
Exit
📧 Email Sending Flow
Load contacts from CSV
Select email template
Enter subject
System personalizes email
Sends email via SMTP
Saves delivery status in history
📊 Sample Output
ali@gmail.com -> Sent  
ahmed@gmail.com -> Sent  
sara@gmail.com -> Sent  
📁 Sample Contact File (CSV)
name,email,company
Ali,ali@gmail.com,HK Academy
Ahmed,ahmed@gmail.com,TechCorp
Sara,sara@gmail.com,DevSoft
🧠 Learning Outcomes
SMTP email automation
File handling in Python
Working with CSV & JSON
Template-based email system
Real-world automation workflow design
⚠️ Important Notes
Use App Password instead of Gmail password
Internet connection is required
Emails may go to spam folder
👨‍💻 Author

Engr. Hashir Ahmed Buriro
Software Engineer | Python Developer

📌 License

This project is for educational purposes.
