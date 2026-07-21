# QuickHaat



## Description
QuickHaat is a full-stack marketplace platform where users can browse services and products, book services, purchase items, manage a digital wallet, and interact with vendor/admin dashboards. The application combines modern frontend development with a secure Node.js backend and MongoDB database.

## Features
- User registration and login
- Google authentication via Firebase
- Email OTP verification
- Service and product catalog
- Category-based browsing
- Product purchase and service booking
- Wallet top-up and transaction tracking
- Vendor and admin dashboards
- Blogs with likes and comments
- Contact form and reviews

## Tech Stack
### Frontend
- React 19
- Vite
- Tailwind CSS
- React Router DOM
- Axios
- Firebase Authentication
- Heroicons / React Icons

### Backend
- Node.js
- Express 5
- MongoDB + Mongoose
- JWT + bcryptjs
- Multer + Cloudinary
- Razorpay
- Resend
- Firebase Admin SDK

## Architecture
QuickHaat follows a modular three-layer architecture:
- Frontend: React pages and components
- Backend: Express routes/controllers/models
- Database: MongoDB collections for users, services, products, bookings, wallet transactions, and content

## Folder Structure
```text
backend/
  controllers/
  models/
  routes/
  middleware/
  config/
  utils/
  uploads/

frontend/
  src/
    components/
    pages/
    context/
    config/
    utils/
```

## Installation
### Frontend
```bash
cd frontend
npm install
```

### Backend
```bash
cd backend
npm install
```

## Environment Variables
Create a .env file in the backend folder with:
```env
MONGO_URI=your_mongodb_connection_string
PORT=5000
JWT_SECRET=your_jwt_secret
RESEND_API_KEY=your_resend_key
RAZORPAY_KEY_ID=your_razorpay_key
RAZORPAY_KEY_SECRET=your_razorpay_secret
```

For the frontend, set:
```env
VITE_API_URL=http://localhost:5000/api
```

## How to Run
### Backend
```bash
cd backend
npm run dev
```

### Frontend
```bash
cd frontend
npm run dev
```

## API Overview
Key endpoints include:
- /api/users/register
- /api/users/login
- /api/services
- /api/products
- /api/purchases/buy
- /api/purchases/book
- /api/wallet/topup
- /api/blogs
- /api/contact

## Screenshots Placeholder
- Home Page
- Services Page
- Products Page
- Admin Dashboard
- Wallet Page

## Future Scope
- Real-time notifications
- Advanced analytics
- Better search and pagination
- More payment methods
- Stronger security hardening

## Author
Ravish

## License
This project is currently unlicensed. Add a license if you plan to share or distribute it publicly.

## Contributing
Contributions are welcome. Please open an issue or submit a pull request with a clear summary of the change.
