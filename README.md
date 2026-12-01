# MarginX – Wholesale Supplier Comparison Platform

**Compare Suppliers. Discover Better Deals. Maximize Your Profit.**

MarginX is a full-stack B2B wholesale comparison platform designed to help Indian shopkeepers discover suppliers, compare product prices, calculate profit margins, and manage wholesale orders through a single platform.

The platform connects shopkeepers with wholesale companies, making product discovery, supplier comparison, and business transactions easier and more efficient.

---

## 🚀 Key Features

### 👤 User Authentication
- Separate registration and login for Shopkeepers and Companies.
- Secure authentication using JWT.
- Password hashing using bcrypt.
- Email OTP verification.
- Role-based access control.

### 🛍️ Product Management
- Browse wholesale products from multiple companies.
- Search and filter products by category and price.
- Company-wise product listings.
- Companies can add, update, and delete their products.
- Minimum Order Quantity (MOQ) support.

### 💰 Profit Margin Calculator
- Calculate profit based on cost price and selling price.
- Display profit percentage for products.
- Identify high-profit product deals.

### 📦 Order Management
- Shopkeepers can place wholesale orders.
- Companies can view incoming orders.
- Track order status.
- Manage order acceptance, rejection, and delivery.

### ❤️ Wishlist Management
- Save products for future reference.
- Manage shortlisted wholesale products.

### 📩 Request for Quotation (RFQ)
- Shopkeepers can submit quotation requests.
- Companies can respond to quotation requests.
- Manage RFQ workflows.

### 🔔 Notifications
- Receive order-related notifications.
- Track unread notifications.
- Mark individual or all notifications as read.

### 👥 Profile Management
- Separate profiles for Shopkeepers and Companies.
- Update profile information.
- Change account passwords.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Frontend structure |
| CSS3 | Styling and responsive UI |
| JavaScript | Frontend functionality |
| Node.js | Backend runtime |
| Express.js | REST API development |
| MongoDB | Database |
| Mongoose | MongoDB object modeling |
| JWT | Authentication |
| bcryptjs | Password hashing |
| Nodemailer | Email OTP verification |

---

## 📂 Project Structure

```text
MarginX/
│
├── config/
│   └── db.js
│
├── controllers/
│   ├── authController.js
│   ├── notificationController.js
│   ├── orderController.js
│   ├── productController.js
│   ├── profileController.js
│   ├── rfqController.js
│   └── wishlistController.js
│
├── middleware/
│   └── auth.js
│
├── models/
│
├── routes/
│
├── seed/
│   └── seed.js
│
├── utils/
│
├── index.html
├── login.html
├── dashboard.html
├── company.html
├── order.html
├── rfq.html
├── script.js
├── style.css
├── server.js
├── package.json
├── package-lock.json
└── README.md
```

---

## ⚙️ Installation & Setup

Follow these steps to run MarginX locally.

### 1. Clone the Repository

```bash
git clone https://github.com/Praveg-2004/MarginX.git
```

### 2. Navigate to the Project Directory

```bash
cd MarginX
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory and add the following configuration:

```env
PORT=5000
FRONTEND_URL=http://localhost:5500

MONGO_URI=your_mongodb_connection_string

JWT_SECRET=your_secure_random_secret
JWT_EXPIRES=7d

SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASS=your_gmail_app_password
SMTP_FROM=your_email@gmail.com
```

**Important:** Replace the placeholder values with your actual MongoDB connection string, JWT secret, and Gmail SMTP credentials.

Never upload your `.env` file or expose your private credentials on GitHub.

### 5. Start the Backend Server

```bash
npm run dev
```

The backend API will run at:

```text
http://localhost:5000
```

### 6. Run the Frontend

Open the project folder in VS Code.

Use the Live Server extension to launch `index.html`.

Make sure the frontend API configuration and `FRONTEND_URL` match your local setup.

---

## 🌱 Sample Data Seeding

MarginX includes a seed script to populate the database with sample companies and products.

Run:

```bash
npm run seed
```

This creates sample data for development and testing.

---

## 🔗 API Modules

The backend provides REST API endpoints for the following modules:

| Module | Base Endpoint |
|---|---|
| Authentication | `/api/auth` |
| Products | `/api/products` |
| Orders | `/api/orders` |
| Notifications | `/api/notifications` |
| Profile | `/api/profile` |
| Wishlists | `/api/wishlists` |
| RFQs | `/api/rfqs` |

Protected endpoints require JWT authentication using:

```http
Authorization: Bearer <JWT>
```

---

## 🔐 Security

- JWT-based authentication.
- Password hashing with bcryptjs.
- Role-based authorization.
- Email OTP verification.
- Authentication rate limiting.
- Environment-based configuration for sensitive credentials.

---

## 🎯 Project Objective

The main objective of MarginX is to simplify wholesale purchasing for Indian shopkeepers by providing a centralized platform to compare suppliers, evaluate product profitability, and manage business transactions.

It aims to improve purchasing decisions, save time, and help shopkeepers identify better wholesale opportunities.

---

## 👨‍💻 Developer

**Praveg Chourasiya**

B.Tech – Computer Science & Engineering

GitHub: [@Praveg-2004](https://github.com/Praveg-2004)

Project Repository: [MarginX](https://github.com/Praveg-2004/MarginX)

---

⭐ If you find this project interesting, consider giving the repository a star!

