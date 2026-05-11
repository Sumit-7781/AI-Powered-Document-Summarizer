#  AI Powered PDF Summarizer

An AI-powered document summarization system that allows users to upload PDF files and generate concise summaries using modern AI techniques.

This project is built using **Python**, **FastAPI**, and a simple frontend interface for smooth user interaction.

---

# Features

*  Upload PDF documents
*  AI-generated summary of PDF content
*  User Login & Signup Authentication
*  FastAPI backend support
*  Simple and responsive frontend
*  SQLite database integration
*  Progressive Web App (PWA) support

---

#  Technologies Used

## Backend

* Python
* FastAPI
* SQLite
* Uvicorn

## Frontend

* HTML
* CSS
* JavaScript

---

# 📁 Project Structure

```bash
PDF-summarizer-main/
│
├── backend/
│   ├── auth.py
│   ├── database.py
│   ├── main.py
│   ├── models.py
│   └── schemas.py
│
├── frontend/
│   ├── app.py
│   ├── index.html
│   ├── login.html
│   ├── signup.html
│   ├── style.css
│   └── sw.js
│
├── requirements.txt
├── app.db
└── TODO.md
```

---

#  Installation & Setup

## 1️ Clone Repository

```bash
git clone https://github.com/your-username/PDF-summarizer.git
cd PDF-summarizer
```

---

## 2️⃣ Create Virtual Environment

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

### Linux / Mac

```bash
python3 -m venv venv
source venv/bin/activate
```

---

## 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

# ▶️ Run the Project

## Start Backend Server

```bash
uvicorn backend.main:app --reload
```

Backend will run on:

```bash
http://127.0.0.1:8000
```

---

## Open Frontend

Open `frontend/index.html` in your browser.



# 🔮 Future Improvements

* 📚 Multiple PDF support
* 🌍 Multi-language summarization
* 🎤 Voice-based summary
* ☁️ Cloud deployment
* 🧠 Advanced AI model integration

---

# 🤝 Contributing

Contributions are welcome.

1. Fork the repository
2. Create a new branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

---

# 📜 License

This project is for educational purposes.

B.Tech CSE Student | AI Enthusiast
