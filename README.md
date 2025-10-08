# Liquor Express - Alcoholic Beverage E-commerce Platform

A modern, responsive full-stack e-commerce platform for online delivery of alcoholic beverages with multiple payment integration options.

## 🚀 Features

### Core Functionality
- Product catalog with filtering and search
- Shopping cart with inventory management
- Multiple payment methods: M-Pesa, Cards, Cash on Delivery
- Order tracking and status updates
- Admin dashboard for management
- Delivery management system

### Payment Integrations
- **M-Pesa STK Push** via Safaricom Daraja API
- **Card Payments** via Paystack/Flutterwave
- **Cash on Delivery** with proof of delivery

### Security & Compliance
- JWT authentication with refresh tokens
- Age verification system
- PCI compliance through hosted payment widgets
- Webhook verification and idempotency
- Rate limiting and security headers

## 🛠️ Tech Stack

### Backend
- Node.js with Express and TypeScript
- PostgreSQL database
- Redis for sessions and caching
- JWT for authentication
- Docker for containerization

### Frontend
- React 18 with TypeScript
- Tailwind CSS for styling
- React Router for navigation
- Axios for API communication
- WebSocket/Polling for real-time updates

### Payment Providers
- Safaricom Daraja API (M-Pesa)
- Paystack or Flutterwave (Card payments)

## 📁 Project Structure

```
liquor-express/
├── backend/                 # Node.js API server
│   ├── src/
│   │   ├── controllers/     # Route handlers
│   │   ├── models/         # Database models
│   │   ├── services/       # Business logic
│   │   ├── middleware/     # Custom middleware
│   │   ├── utils/          # Helper functions
│   │   └── types/          # TypeScript definitions
│   ├── migrations/         # Database migrations
│   ├── tests/              # Backend tests
│   └── package.json
├── frontend/               # React application
│   ├── src/
│   │   ├── components/     # Reusable components
│   │   ├── pages/         # Page components
│   │   ├── hooks/         # Custom React hooks
│   │   ├── utils/         # Helper functions
│   │   ├── types/         # TypeScript definitions
│   │   └── styles/        # CSS/Tailwind styles
│   ├── public/            # Static assets
│   ├── tests/             # Frontend tests
│   └── package.json
├── shared/                # Shared code between frontend/backend
│   └── types/            # Shared TypeScript definitions
├── docker/               # Docker configuration
├── docs/                # Documentation
└── package.json         # Root package.json for scripts
```

## 🗄️ Database Schema

Key tables:
- `users` - Customer and admin accounts
- `products` - Alcoholic beverages with ABV, stock, etc.
- `carts` - Shopping cart sessions
- `orders` - Customer orders with payment status
- `payments` - Payment transaction records
- `addresses` - Delivery addresses
- `inventory_locks` - Temporary stock reservations
- `webhook_logs` - Payment provider webhook records

## 🔧 Setup Instructions

1. **Clone and install dependencies:**
   ```bash
   npm install
   cd backend && npm install
   cd ../frontend && npm install
   ```

2. **Environment setup:**
   Copy `.env.example` to `.env` and configure:
   - Database credentials
   - Redis connection
   - JWT secrets
   - Payment provider keys (Daraja, Paystack/Flutterwave)

3. **Database setup:**
   ```bash
   npm run db:migrate
   npm run db:seed
   ```

4. **Run development servers:**
   ```bash
   # Backend
   npm run dev:backend
   
   # Frontend
   npm run dev:frontend
   ```

## 📋 API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `POST /api/auth/refresh` - Refresh tokens
- `POST /api/auth/logout` - User logout

### Products
- `GET /api/products` - List products with filters
- `GET /api/products/:id` - Get product details
- `POST /api/products` - Create product (admin)
- `PUT /api/products/:id` - Update product (admin)

### Cart
- `GET /api/cart` - Get user cart
- `POST /api/cart` - Add item to cart
- `PUT /api/cart/:itemId` - Update cart item
- `DELETE /api/cart/:itemId` - Remove item from cart

### Checkout & Payments
- `POST /api/checkout` - Create order
- `POST /api/pay/mpesa/initiate` - Initiate M-Pesa payment
- `POST /api/pay/card/initiate` - Initiate card payment
- `POST /api/webhook/mpesa` - M-Pesa webhook
- `POST /api/webhook/paystack` - Paystack webhook

### Orders
- `GET /api/orders` - User orders list
- `GET /api/orders/:id` - Order details
- `GET /api/orders/:id/status` - Order status
- `PUT /api/orders/:id/status` - Update order status (admin)

## 🚀 Deployment

The application is Docker-ready with:
- Multi-stage Dockerfiles
- Docker Compose for local development
- Kubernetes manifests for production
- CI/CD pipeline configuration

## 📞 Support

For technical support or questions about the payment integrations, refer to:
- [Safaricom Daraja Documentation](https://developer.safaricom.co.ke/)
- [Paystack Documentation](https://paystack.com/docs/)
- [Flutterwave Documentation](https://flutterwave.com/docs/)