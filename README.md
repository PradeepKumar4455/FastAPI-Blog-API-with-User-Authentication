# 📘 FastAPI Blog API with User Authentication  

A complete CRUD API for managing blog posts, built using **FastAPI**.  
This project demonstrates how to implement user authentication, secure endpoints, and CRUD operations, while leveraging FastAPI’s high performance and automatic documentation features.  

---

## 🚀 Features  
- 🔐 **User Authentication** (Sign up & Login)  
- ✍️ **CRUD Operations** for blog posts  
- ✅ **Data validation** with Pydantic  
- 📖 **Interactive API docs** with Swagger UI & ReDoc  
- ⚡ Built on **FastAPI** (powered by Starlette) – one of the fastest Python frameworks  

---

## 🛠 Tech Stack  
- **Backend:** FastAPI, Python  
- **Validation:** Pydantic  
- **Framework Base:** Starlette  
- **Docs:** Swagger UI / ReDoc  

---

## 📂 Project Structure  
```
.
├── main.py          # Entry point of the application
├── models.py        # Pydantic models (User, Blog)
├── auth.py          # Authentication logic
├── crud.py          # CRUD operations
└── requirements.txt # Dependencies
```

---

## ⚙️ Installation & Setup  

1. **Clone the repo**  
```bash
git clone https://github.com/your-username/fastapi-blog-api.git
cd fastapi-blog-api
```

2. **Create a virtual environment**  
```bash
python -m venv venv
source venv/bin/activate   # On Mac/Linux
venv\Scripts\activate      # On Windows
```

3. **Install dependencies**  
```bash
pip install -r requirements.txt
```

4. **Run the server**  
```bash
uvicorn main:app --reload
```

---

## 🔗 API Endpoints  

### User Authentication  
- `POST /signup` → Register a new user  
- `POST /login` → Login and get token  

### Blog  
- `POST /blogs/` → Create blog post  
- `GET /blogs/` → Get all blogs  
- `GET /blogs/{id}` → Get blog by ID  
- `PUT /blogs/{id}` → Update blog  
- `DELETE /blogs/{id}` → Delete blog  

---

## 📖 API Documentation  
- Swagger UI → [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)  
- ReDoc → [http://127.0.0.1:8000/redoc](http://127.0.0.1:8000/redoc)  

---

## 🤝 Contributing  
Contributions are welcome! Feel free to fork the repo and create a pull request.  

---

## 📜 License  
This project is licensed under the MIT License.  
