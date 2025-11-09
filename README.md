# Flask Blog Platform 📝

![Demo](Animation.gif)

A complete blog application built with Flask — includes secure user authentication, hashed passwords,
role-based access control, full CRUD for blog posts, and user commenting. Styled with Bootstrap and powered by SQLAlchemy.


## 🔐 Features

- User registration with hashed + salted passwords (`pbkdf2:sha256`)
- Login/logout with session management (Flask-Login)
- Admin-only access to post creation, editing, and deletion
- Rich text editing using CKEditor
- Commenting system for authenticated users
- Gravatar integration for user avatars
- Secure route protection with `@login_required` and `@admin_only`
- Flash messages for form validation and feedback
- Environment variable-based config (`.env`)


## 🚀 How to Run

1. Clone the repo:
```bash
git clone https://github.com/TabasomJebreili/flask-blog-platform-secure.git
cd flask-blog-platform-secure
```

2. Set up virtual environment (optional but recommended):
```bash
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
```

3. Install requirements:
```bash
pip install -r requirements.txt
```

4. Create a `.env` file in the root folder:
```
FLASK_KEY=your-secret-key
BD_URI=sqlite:///blog.db
```

5. Run the app:
```bash
python main.py
```

Then open [http://127.0.0.1:5000](http://127.0.0.1:5000) in your browser.


## 👤 Admin Access

By default, the **first registered user** becomes the admin (`id == 1`) and gains access to:
- Create new blog posts (`/new-post`)
- Edit posts (`/edit-post/<id>`)
- Delete posts (`/delete/<id>`)

All other users can read posts and add comments if logged in.


## 🗂 Project Structure

```
.
├── main.py
├── forms.py
├── templates/
│   ├── base.html
│   ├── index.html
│   ├── post.html
│   ├── make-post.html
│   ├── login.html
│   ├── register.html
│   ├── about.html
│   └── contact.html
├── static/
│   └── css/
│       └── styles.css
├── blog.db
├── .env
└── requirements.txt
```


## 📝 Developer Note

> This is one of the most complete and real-world Flask projects I’ve built — it combines database modeling,
> secure authentication, admin roles, forms, frontend design, and user interaction in a single cohesive web application.


## 🔖 License

MIT — free to use for learning and personal projects.
