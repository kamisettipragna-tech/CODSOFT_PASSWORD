# 🔐 Password Generator Web App

A modern, fully functional password generator web application built with Python Flask and vanilla JavaScript. This project was developed as part of my internship at **CodSoft**.

![Python](https://img.shields.io/badge/python-3.8+-blue)
![Flask](https://img.shields.io/badge/flask-2.0+-orange)
![License](https://img.shields.io/badge/license-MIT-green)
![Status](https://img.shields.io/badge/status-completed-success)

---

## 📋 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Live Demo](#-live-demo)
- [Screenshots](#-screenshots)
- [Installation](#-installation)
- [How to Use](#-how-to-use)
- [Password Strength Guide](#-password-strength-guide)
- [Project Structure](#-project-structure)
- [Contributing](#-contributing)
- [License](#-license)
- [Author](#-author)
- [Acknowledgments](#-acknowledgments)

---

## ✨ Features

- ✅ **Real-time Password Generation** - Instant results as you customize
- ✅ **Customizable Length** - Adjust from 4 to 50 characters
- ✅ **Character Type Selection** - Choose from Uppercase, Lowercase, Numbers, Symbols
- ✅ **Password Strength Indicator** - Visual feedback (Weak, Medium, Strong)
- ✅ **Copy to Clipboard** - One-click copy functionality
- ✅ **History Tracking** - Stores last 10 generated passwords
- ✅ **Keyboard Support** - Press Enter to generate new password
- ✅ **Auto-generate** - Updates automatically on slider/checkbox change
- ✅ **Responsive Design** - Works on desktop, tablet, and mobile
- ✅ **Persistent History** - Saves locally in browser

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| **Python 3.8+** | Backend server |
| **Flask 2.0+** | Web framework |
| **HTML5** | Structure |
| **CSS3** | Styling & animations |
| **JavaScript (ES6)** | Frontend logic & interactivity |
| **LocalStorage API** | History persistence |

## 📦 Installation

### Prerequisites
- Python 3.8 or higher
- pip (Python package manager)

### Step-by-Step Guide

**1. Clone the repository**
```bash
git clone https://github.com/yourusername/password-generator.git
cd password-generator
2. Create a virtual environment (optional but recommended)

bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
3. Install dependencies

bash
pip install flask
4. Run the application

bash
python app.py
5. Open your browser

text
http://localhost:5000
🎯 How to Use
Using Mouse/Click
Adjust Length - Drag the slider to set password length (4-50)

Select Character Types - Check/uncheck options:

✅ Uppercase (A-Z)

✅ Lowercase (a-z)

✅ Numbers (0-9)

✅ Symbols (!@#$)

Generate Password - Click "Generate New Password" button

Copy Password - Click 📋 button to copy to clipboard

View History - See last 10 generated passwords

Using Keyboard
Key	Action
Enter	Generate new password
Click Copy	Copy password to clipboard
🔒 Password Strength Guide
Strength	Requirements	Security Level
Weak 🔓	Length < 8 or limited character types	❌ Not Recommended
Medium 🔐	Length 8-12 with mixed character types	⚠️ Acceptable
Strong 🔒	Length 12+ with all character types	✅ Highly Secure
Tips for Strong Passwords
✅ Use at least 12 characters

✅ Include uppercase and lowercase letters

✅ Add numbers and symbols

✅ Avoid common words or patterns

✅ Don't reuse passwords across different accounts

📂 Project Structure
text
password-generator/
│
├── app.py                 # Flask backend
├── templates/
│   └── index.html         # Main HTML with CSS & JS
├── README.md              # Project documentation
└── requirements.txt       # Python dependencies
🧪 Testing
Test the password generator with these scenarios:

Test Case	Length	Options	Expected Result
Default	12	All checked	Strong password
Short	4	All checked	Weak password
Long	30	All checked	Strong password
Only Letters	12	Uppercase + Lowercase	Medium password
Only Numbers	12	Numbers only	Weak password
All Options	20	All checked	Strong password
🤝 Contributing
Contributions are welcome! Here's how:

Fork the repository

Create a feature branch (git checkout -b feature/AmazingFeature)

Commit changes (git commit -m 'Add AmazingFeature')

Push to branch (git push origin feature/AmazingFeature)

Open a Pull Request

📝 License
This project is licensed under the MIT License - see the LICENSE file for details.

👩‍💻 Author
Your Name

GitHub: @yourusername

LinkedIn: Your LinkedIn

Portfolio: Your Portfolio

🙏 Acknowledgments
CodSoft - For providing this internship opportunity

Flask Community - For the amazing web framework

Open Source Community - For endless learning resources

📧 Contact
Have questions or suggestions? Feel free to reach out!

Email: your.email@example.com

LinkedIn: Your LinkedIn

⭐ Show Your Support
If you found this project helpful, please give it a ⭐ on GitHub!

📊 Project Status
https://img.shields.io/badge/status-completed-success
https://img.shields.io/github/last-commit/yourusername/password-generator
https://img.shields.io/github/repo-size/yourusername/password-generator

Made with ❤️ for CodSoft Internship

text

---

## 📁 **requirements.txt**

```txt
Flask==2.3.3
🔧 QUICK EDIT BEFORE UPLOADING
Replace these with your details:

Placeholder	Replace With
yourusername	Your GitHub username
Your Name	Your full name
your.email@example.com	Your email
[Link to your video]	Your demo video URL
📸 ADD YOUR SCREENSHOTS
Option 1: Create images folder
Create images/ folder in your project

Add screenshots:

main-interface.png

generating-password.png

strength-indicator.png

Update README links:

markdown
![Main Interface](images/main-interface.png)
Option 2: Use Imgur
Upload to imgur.com

Copy image URL

Replace placeholder links

🚀 UPLOAD TO GITHUB
bash
# Initialize git
git init

# Add all files
git add .

# Commit
git commit -m "Add Password Generator - CodSoft Task 3"

# Add remote
git remote add origin https://github.com/yourusername/password-generator.git

# Push
git branch -M main
git push -u origin main
