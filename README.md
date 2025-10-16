# 🌍 Universal Translator App

An intelligent web application that allows users to **translate JSON i18n files** or plain text into multiple languages using **AI-powered translation APIs**.

This project was developed during my **summer internship** to explore the intersection of **AI, web development, and localization technologies**.

---

## 🚀 Features

✅ Import a JSON i18n file  
✅ Automatically detect and translate keys into any target language  
✅ Edit translations manually before export  
✅ Export the translated file in JSON format  
✅ Manage translation history and user authentication  
✅ Built with modern frameworks: **Angular (frontend)** & **Symfony (backend)**  

---

## 🛠️ Tech Stack

| Layer | Technology |
|--------|-------------|
| Frontend | Angular (Standalone Components, TailwindCSS) |
| Backend | Symfony 7 (API Platform, JWT Authentication) |
| Database | PostgreSQL |
| AI Translation | LibreTranslate / HuggingFace |
| Authentication | JWT-based login & register system |

---

## ⚙️ Installation & Setup

### 1. Clone the repository Frontend (Angular)
```bash
git clone https://github.com/mohamedalibahloul/universal-translator-app.git
cd universal-translator-app


### 2. Frontend (Angular)
cd frontend
npm install
ng serve
App runs on: http://localhost:4200

### 3. Backend (Symfony)
cd backend
composer install
php bin/console doctrine:migrations:migrate
symfony server:start
API runs on: http://127.0.0.1:8000


👨‍💻 Author

Mohamed Ali Bahloul
📧 : mohamedalibahloul123@gmail.com
🔗 LinkedIn Profile : https://www.linkedin.com/in/mohamed-ali-bahloul-0843b2262/


⭐ Contribute
If you find this project useful, feel free to star the repo 🌟, fork it, or open issues/pull requests. 
