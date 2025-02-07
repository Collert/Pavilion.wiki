### **1. Clone the Repository**
```bash
git clone https://github.com/Collert/Pavilion.git
cd Pavilion
```

### **2. Set Up a Virtual Environment**
```bash
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
```

### **3. Install Dependencies**
```bash
pip install -r requirements.txt
```

### **4. Apply Database Migrations**
```bash
python manage.py migrate
```

### **5. Create a Superuser** (for admin access)
```bash
python manage.py createsuperuser
```

### **6. Run the Development Server**
```bash
python manage.py runserver
```
The application will be accessible at `http://127.0.0.1:8000/`