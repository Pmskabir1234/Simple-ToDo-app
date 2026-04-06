# 📝 Simplr ToDo App

A clean, minimal To-Do application built with **Python** and **Streamlit**, featuring user authentication powered by **Django REST Framework + JWT**.

---

## 🚀 Features

- ✅ Add, complete, and delete tasks
- 🔐 Secure login/logout via Django authentication
- 🪙 JWT-based session management
- 👤 Per-user task isolation
- 🌐 Simple, responsive Streamlit UI

---

## 🏗️ Architecture

```
User → Streamlit UI (port 8501)
            ↕ REST API calls (JWT)
       Django Backend (port 8000)
            ↕
         SQLite / PostgreSQL DB
```

Two services run in parallel:
- **Streamlit** — the frontend UI (todo interface + login page)
- **Django** — the auth backend (issues and verifies JWT tokens)



---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/Pmskabir1234/Simple-ToDo-App.git
cd Simplr-ToDo-App
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

**`requirements.txt`**
```
streamlit
requests
django
djangorestframework
djangorestframework-simplejwt
django-cors-headers
```

---

## 🔧 Setup & Running

### Start the Django Auth Server

```bash
cd django_auth
python manage.py migrate
python manage.py createsuperuser   # create your first user
python manage.py runserver 8000
```

### Start the Streamlit App

In a new terminal:

```bash
cd streamlit_app
streamlit run app.py
```

Then open **http://localhost:8501** in your browser.

---

## 🔐 Adding Django Authentication to Streamlit

This app uses Django as a dedicated auth backend. Here's how it works:

### Django exposes two endpoints:

| Endpoint | Method | Description |
|---|---|---|
| `/api/token/` | POST | Login — returns JWT access + refresh tokens |
| `/api/token/refresh/` | POST | Refresh an expired access token |
| `/api/me/` | GET | Returns current user info (requires Bearer token) |

### Streamlit calls Django to verify users:

```python
# auth.py
import requests, streamlit as st

DJANGO_URL = "http://localhost:8000"

def login(username, password):
    resp = requests.post(f"{DJANGO_URL}/api/token/", json={
        "username": username, "password": password
    })
    return resp.json() if resp.status_code == 200 else None

def login_page():
    st.title("🔐 Login")
    username = st.text_input("Username")
    password = st.text_input("Password", type="password")
    if st.button("Login"):
        tokens = login(username, password)
        if tokens:
            st.session_state["access_token"] = tokens["access"]
            st.session_state["logged_in"] = True
            st.rerun()
        else:
            st.error("Invalid credentials")
```

### Wrap your app with an auth gate in `app.py`:

```python
from auth import login_page, logout

if not st.session_state.get("logged_in"):
    login_page()
    st.stop()

# ✅ Only logged-in users reach here
st.title("📝 Simplr ToDo")
```

---

## 🛠️ Django Backend Setup (Quick Reference)

**`settings.py`**
```python
INSTALLED_APPS += ['rest_framework', 'corsheaders']
MIDDLEWARE = ['corsheaders.middleware.CorsMiddleware', ...]
CORS_ALLOW_ALL_ORIGINS = True  # restrict in production
```

**`urls.py`**
```python
from rest_framework_simplejwt.views import TokenObtainPairView, TokenRefreshView

urlpatterns = [
    path('api/token/', TokenObtainPairView.as_view()),
    path('api/token/refresh/', TokenRefreshView.as_view()),
    path('api/me/', MeView.as_view()),
]
```

---

## 🔒 Security Notes for Production

- Set `CORS_ALLOWED_ORIGINS` to your Streamlit domain only (not `*`)
- Use **HTTPS** for both services
- Store secrets in environment variables (`.env` + `python-dotenv`)
- Consider token refresh logic for long sessions

---

## 🤝 Contributing

Pull requests are welcome! For major changes, please open an issue first.

1. Fork the repo
2. Create your feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m 'Add your feature'`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a Pull Request

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

## 👨‍💻 Author

**Pmskabir1234** — [GitHub Profile](https://github.com/Pmskabir1234)
