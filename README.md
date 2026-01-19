# 📦 Inventory Management System

A **full-stack Django Inventory Management System** designed to manage products, users, and inventory efficiently.
This project demonstrates strong backend logic, authentication, and clean UI implementation — with an extra fun feature included 🎮.

---

## 🌟 Project Highlights

✔️ Secure authentication (Google OAuth)
✔️ Inventory CRUD operations
✔️ User-friendly dashboard
✔️ Integrated Wordle mini-game
✔️ Clean Django architecture
✔️ Ready for real-world deployment
✔️ Built with scalability in mind

---

## 🧠 Technologies & Languages Used

### 🔹 Programming Languages

* **Python** – Backend logic
* **JavaScript (ES6+)** – Client-side interaction
* **HTML5** – Structure
* **CSS3** – Styling

### 🔹 Frameworks & Libraries

* **Django** – Backend framework
* **Django Allauth** – Authentication
* **SQLite** – Database
* **Bootstrap** – Responsive UI

### 🔹 Tools & Platforms

* **Git & GitHub** – Version control
* **Virtualenv** – Environment isolation
* **Google OAuth** – Secure login
* **VS Code** – Development environment

---

## ✨ Features

* 🔐 User authentication (Email + Google login)
* 📦 Inventory management (Add / Edit / Delete items)
* 📊 Clean UI with responsive design
* 🎮 Wordle game included for engagement
* ⚡ Fast and lightweight
* 🧱 MVC-based Django architecture
* 🔄 Easy to extend and scale

---

## 📁 Project Structure

```bash
Inventory-Management-System/
│── mainapp/                  # Main application logic
│── templates/                # HTML templates
│── static/                   # CSS, JS, assets
│── inventory_management/     # Django project settings
│── db.sqlite3                # Database
│── manage.py                 # Django runner
│── requirements.txt          # Dependencies
```

---

## 🚀 Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/mohammadbjoma/Inventory-Management-System.git
cd Inventory-Management-System
```

### 2️⃣ Create Virtual Environment

```bash
python -m venv venv
source venv/bin/activate      # macOS/Linux
venv\Scripts\activate         # Windows
```

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 4️⃣ Apply Migrations

```bash
python manage.py migrate
```

### 5️⃣ Run Server

```bash
python manage.py runserver
```

📍 App will run on:

```
http://127.0.0.1:8000/
```

---

## 🔐 Google Authentication Setup

1. Go to **Google Cloud Console**
2. Create OAuth credentials
3. Add redirect URI:

   ```
   http://localhost:8000/accounts/google/login/callback/
   ```
4. Add credentials to `.env` or `settings.py`

---

## 🎮 Wordle Game

This project includes a **Wordle-style mini game** built with JavaScript as a bonus feature to show:

* Frontend logic skills
* Game mechanics
* DOM manipulation

---

## 🧪 Future Improvements

* Role-based access (Admin / Staff)
* Product analytics dashboard
* REST API integration
* React frontend
* PostgreSQL database

---

## 🤝 Contribution

Feel free to:

* Fork the repo
* Open issues
* Submit pull requests
* Suggest features

All contributions are welcome!

---

## 📄 License

This project is licensed under the **MIT License**.

---

## 👨‍💻 Author

**Mohammad Joma**
📧 Email: [engmohamadjoma@gmail.com](mailto:engmohamadjoma@gmail.com)
🔗 GitHub: [github.com/mohammadbjoma](https://github.com/mohammadbjoma)

---

⭐ If you like this project, don’t forget to **star the repo**!
