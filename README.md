# 🥒 HomeMade Pickles & Snacks — Taste the Best

A cloud-enabled Flask e-commerce platform for authentic handcrafted pickles and snacks, deployed on AWS EC2 with DynamoDB.

## 🚀 Quick Start (Local)

```bash
cd "Home Made Pickles1"
python3 -m venv venv
source venv/bin/activate        # Mac/Linux
# venv\Scripts\activate         # Windows
pip install -r requirements.txt
python3 app.py
# Open http://localhost:5000
```

## ☁️ AWS Setup Required

1. **DynamoDB Tables** (region: `ap-south-1`):
   - `Users` — Partition key: `username` (String)
   - `Orders` — Partition key: `order_id` (String)

2. **IAM Role**: `EC2-DynamoDB-HomepicklesRole` with `AmazonDynamoDBFullAccess`

3. **EC2 Instance**: Amazon Linux 2, t2.micro, security groups open on ports 22, 80, 5000

## 📁 Project Structure

```
Home Made Pickles1/
├── app.py              # Flask application (routes, DynamoDB, products)
├── requirements.txt    # Python dependencies
├── templates/
│   ├── base.html       # Shared navbar + cart panel
│   ├── index.html      # Landing page
│   ├── login.html      # Login form
│   ├── signup.html     # Registration form
│   ├── home.html       # Homepage with featured products
│   ├── veg_pickles.html
│   ├── non_veg_pickles.html
│   ├── snacks.html
│   ├── checkout.html   # Order form + payment
│   └── sucess.html     # Order confirmation
└── static/
    └── css/
        └── style.css   # Complete stylesheet
```

## 🛒 Features

- ✅ User registration & login (Werkzeug password hashing)
- ✅ 22 products across 3 categories with weight-based pricing
- ✅ Cart management with live updates (localStorage)
- ✅ Checkout with DynamoDB order persistence
- ✅ Session-based authentication with route guards
- ✅ Responsive design

## 🔧 Production Deployment (EC2)

```bash
# Run with Gunicorn
gunicorn --workers 3 --bind 0.0.0.0:5000 app:app
```

---
*"Preserving Traditions, One Jar at a Time."*
