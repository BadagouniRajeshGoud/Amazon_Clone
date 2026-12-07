# Amazon Clone | E-Commerce REST API

A modular e-commerce backend inspired by Amazon, built with **Python, Django and Django REST Framework**. It models products, customer profiles, addresses and orders with a relational database design and exposes full CRUD REST endpoints, with data management through the Django admin.

> **Note:** This is an educational project. It is not affiliated with or endorsed by Amazon.

## Features

- Three Django apps: `products`, `profiles` and `orders`, each with its own models, serializers, views and URLs
- Relational database design with foreign keys, a one-to-one relation and protected deletes to preserve data integrity
- CRUD REST endpoints built with DRF `ModelViewSet`, serializers and `DefaultRouter`
- Order lifecycle tracking (status and payment status) with line items and shipping address
- Django admin configured for managing all data

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Django | Web framework |
| Django REST Framework | REST API development |
| SQLite3 | Database (development) |

## Data Model

| App | Model | Key fields |
|---|---|---|
| products | Category | name |
| products | Product | name, SKU, price, MRP, stock, category |
| profiles | Profile | user (one-to-one), phone number, date of birth, profile image |
| profiles | Address | user, full name, phone, address lines, city, state, postal code, country, type (Home/Work/Other), default flag |
| orders | Order | user, shipping address, status, payment status, total amount, timestamps |
| orders | OrderItem | order, product, quantity, price |

**Order status:** Pending, Confirmed, Shipped, Out for Delivery, Delivered, Cancelled
**Payment status:** Pending, Paid, Failed, Refunded

## API Endpoints

All endpoints are served under `/api/` and support list, create, retrieve, update and delete.

| Resource | Endpoint |
|---|---|
| Categories | `/api/categories/` |
| Products | `/api/products/` |
| Users | `/api/users/` |
| Profiles | `/api/profiles/` |
| Addresses | `/api/addresses/` |
| Orders | `/api/orders/` |
| Order items | `/api/order-items/` |
| Admin panel | `/admin/` |

The browsable API root is available at `http://127.0.0.1:8000/api/`.

## Project Structure

```text
Amazon_Clone/
├── manage.py
├── requirements.txt
├── amazon_clone/     # Project settings, root URLs, ASGI/WSGI
├── products/         # Category and Product models, serializers, views, URLs
├── profiles/         # User, Profile and Address models, serializers, views, URLs
└── orders/           # Order and OrderItem models, serializers, views, URLs
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/BadagouniRajeshGoud/Amazon_Clone.git
cd Amazon_Clone
```

### 2. Create and activate a virtual environment

```bash
python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # macOS / Linux
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Apply migrations

```bash
python manage.py migrate
```

### 5. (Optional) Create an admin user

```bash
python manage.py createsuperuser
```

### 6. Run the server

```bash
python manage.py runserver
```

Open `http://127.0.0.1:8000/api/` for the API and `http://127.0.0.1:8000/admin/` for the admin panel.

## Limitations and Future Work

- No authentication or permission rules yet; endpoints are open for development use
- Order totals are stored fields and are not yet calculated automatically from order items
- No payment gateway, shopping cart, search or reviews yet
- SQLite is used for development; a production setup would use PostgreSQL or MySQL

## Developer

**Rajeshgoud Badagouni**
Python | Django | REST APIs | SQL
GitHub: [BadagouniRajeshGoud](https://github.com/BadagouniRajeshGoud)
