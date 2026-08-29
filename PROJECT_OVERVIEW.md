# Açaí Shop - E-Commerce Platform

## Project Overview
A full-stack e-commerce platform for selling açaí drinks online in Florida. The platform enables customers to browse products, create accounts, place orders, and receive marketing communications while allowing distributors to manage inventory and sales.

## Features

### Core E-Commerce
- ✅ Product Listings & Catalog
- ✅ Shopping Cart System
- ✅ Secure Checkout & Payments (Stripe)
- ✅ Order Management & Tracking
- ✅ Customer Accounts & Profiles

### Marketing & Communication
- ✅ Email Marketing Campaigns (SendGrid)
- ✅ SMS Notifications (Twilio)
- ✅ Social Media Integration
- ✅ Newsletter Signup
- ✅ Customer Reviews & Ratings

### Business Management
- ✅ Distributor Dashboard
- ✅ Inventory Management
- ✅ Sales Analytics & Reporting
- ✅ Customer Database
- ✅ Order History

## Technology Stack

### Frontend
- **Framework:** React 18 + TypeScript
- **Styling:** Tailwind CSS
- **State Management:** Redux Toolkit
- **Forms:** React Hook Form
- **HTTP Client:** Axios
- **Deployment:** Vercel

### Backend
- **Runtime:** Node.js
- **Framework:** Express.js
- **Database:** PostgreSQL
- **Authentication:** JWT + bcrypt
- **API Documentation:** Swagger/OpenAPI
- **Deployment:** Railway or Heroku

### Third-Party Services
- **Payments:** Stripe API
- **Email:** SendGrid
- **SMS:** Twilio
- **File Storage:** AWS S3 or Cloudinary
- **Analytics:** Google Analytics

## Project Structure

```
acai-shop/
├── frontend/                  # React application
│   ├── src/
│   │   ├── components/       # Reusable UI components
│   │   ├── pages/           # Page components
│   │   ├── store/           # Redux store
│   │   ├── services/        # API services
│   │   └── styles/          # Global styles
│   └── package.json
├── backend/                   # Node.js/Express server
│   ├── src/
│   │   ├── routes/          # API routes
│   │   ├── controllers/      # Request handlers
│   │   ├── models/          # Database models
│   │   ├── middleware/      # Custom middleware
│   │   ├── services/        # Business logic
│   │   └── config/          # Configuration files
│   └── package.json
├── database/                  # Database schemas & migrations
│   └── migrations/
├── docs/                      # Documentation
├── .env.example              # Environment variables template
├── docker-compose.yml        # Docker configuration
└── README.md
```

## Getting Started

### Prerequisites
- Node.js v18+
- PostgreSQL 14+
- npm or yarn
- Git

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/pdissel937-dev/acai-shop.git
   cd acai-shop
   ```

2. **Install dependencies:**
   ```bash
   # Frontend
   cd frontend
   npm install
   
   # Backend
   cd ../backend
   npm install
   ```

3. **Setup environment variables:**
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

4. **Setup database:**
   ```bash
   npm run migrate
   ```

5. **Run the application:**
   ```bash
   # Backend (from backend directory)
   npm run dev
   
   # Frontend (from frontend directory)
   npm start
   ```

## API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout

### Products
- `GET /api/products` - List all products
- `GET /api/products/:id` - Get product details
- `POST /api/products` - Create product (admin)
- `PUT /api/products/:id` - Update product (admin)

### Orders
- `GET /api/orders` - Get user orders
- `POST /api/orders` - Create new order
- `GET /api/orders/:id` - Get order details
- `PUT /api/orders/:id` - Update order status (admin)

### Customers
- `GET /api/customers/:id` - Get customer profile
- `PUT /api/customers/:id` - Update customer profile
- `GET /api/customers/:id/orders` - Get customer orders

## Environment Variables

```
# Database
DATABASE_URL=postgresql://user:password@localhost:5432/acai_shop

# JWT
JWT_SECRET=your_jwt_secret_key
JWT_EXPIRY=7d

# Stripe
STRIPE_PUBLIC_KEY=pk_test_...
STRIPE_SECRET_KEY=sk_test_...

# SendGrid
SENDGRID_API_KEY=SG_...

# Twilio
TWILIO_ACCOUNT_SID=...
TWILIO_AUTH_TOKEN=...
TWILIO_PHONE_NUMBER=...

# Frontend
REACT_APP_API_URL=http://localhost:5000
```

## Development Workflow

1. Create a feature branch: `git checkout -b feature/your-feature`
2. Make your changes and commit: `git commit -m "Add your feature"`
3. Push to GitHub: `git push origin feature/your-feature`
4. Create a Pull Request for review

## Deployment

### Frontend (Vercel)
```bash
npm run build
vercel deploy
```

### Backend (Railway/Heroku)
```bash
git push heroku main
```

## Testing

```bash
# Run tests
npm test

# Coverage report
npm run test:coverage
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to your fork
5. Submit a Pull Request

## License

MIT License - feel free to use this project for your business

## Contact & Support

For questions or support, contact: [Your Email]

---

**Next Steps:**
- [ ] Set up frontend project structure
- [ ] Set up backend project structure
- [ ] Create database schema
- [ ] Implement authentication system
- [ ] Build product catalog
- [ ] Integrate Stripe payments
- [ ] Set up email/SMS integration
- [ ] Deploy to production
