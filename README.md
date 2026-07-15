# 🔐 BruteShield - Password Strength Checker

BruteShield is a Flask-based web application that checks the strength of a password, generates its SHA-256 hash, and securely stores only strong passwords.

## 🚀 Features

- Password strength analysis
- SHA-256 password hashing
- Strength percentage indicator
- Stores only strong passwords (70% or higher)
- Simple and responsive user interface
- Password security guidelines

## 🛠️ Technologies Used

- Python
- Flask
- HTML5
- CSS3
- SHA-256 (hashlib)
- Regular Expressions (re)

## 📂 Project Structure

```
Password Strength Checker/
│
├── app.py
├── passwords.txt
├── README.md
│
├── templates/
│   └── index.html
│
└── static/
    └── style.css
```

## ⚙️ Installation

1. Clone the repository

```bash
git clone https://github.com/yourusername/BruteShield.git
```

2. Open the project folder

```bash
cd BruteShield
```

3. Install Flask

```bash
pip install flask
```

4. Run the application

```bash
python app.py
```

5. Open your browser

```
http://127.0.0.1:5000
```

## 🔒 Password Strength Criteria

A password earns points for:

- Minimum 8 characters
- Lowercase letters
- Uppercase letters
- Numbers
- Special characters

Passwords with a strength score of **70% or above** are stored in `passwords.txt`.

## 📸 Output

- Password strength percentage
- SHA-256 hashed password
- Original password
- Progress bar showing strength

## 📌 Future Improvements

- Password visibility toggle
- Copy hashed password button
- Password breach detection
- Dark/Light mode
- Password history management
- Database storage
- Login system

## 👩‍💻 Author

**Isha Sawant**

## 📄 License

This project is created for educational purposes.