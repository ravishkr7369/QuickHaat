# QuickHaat Project Documentation

## 1. Project Overview

### Project Name
QuickHaat (also branded as Elite Crew in some UI copy)

### One-line Description
A full-stack marketplace application where users can browse services and products, book services, purchase products, manage a digital wallet, and interact with admin/vendor dashboards.

### Problem Statement
Many local service and product marketplaces lack a single platform where users can:
- discover services and products in one place,
- make secure transactions,
- manage wallet balances,
- communicate with vendors/admins, and
- view their booking/purchase history.

### Solution
QuickHaat solves this by combining:
- a React-based frontend for browsing and transactions,
- an Express + MongoDB backend for business logic and data storage,
- role-based access for users, vendors, and admins,
- payment and wallet workflows for purchases/bookings,
- media uploads via Cloudinary.

### Key Features
- User registration and login
- Google authentication via Firebase
- Email OTP verification
- Service and product catalog
- Category-based browsing
- Product purchase and service booking
- Wallet top-up and transaction history
- Vendor and admin dashboards
- Blogs with likes and comments
- Contact form
- Review system for services/products

### Target Users
- End customers looking for services/products
- Vendors who want to publish offerings
- Admins who manage categories, content, approvals, and transactions

---

## 2. Tech Stack

### Frontend
- Framework: React 19
- Build Tool: Vite
- Styling: Tailwind CSS
- Routing: React Router DOM
- API Calling: Axios
- State Management: React Context API (AuthContext)
- Authentication: Firebase Authentication + JWT-based backend sessions
- Other Packages: Heroicons, React Icons, use-places-autocomplete, @react-google-maps/api

### Backend
- Runtime: Node.js
- Framework: Express 5
- Authentication: JWT + Firebase Admin SDK
- Middleware: CORS, custom auth/role middleware
- Validation: Manual validation inside controllers
- File Upload: Multer
- Cloud Storage: Cloudinary via multer-storage-cloudinary
- Security Packages: bcryptjs, jsonwebtoken
- Other Packages: Mongoose, Razorpay, Resend, Twilio, dotenv

### Database
- Database Name: MongoDB
- Collections: Users, Services, Products, ServiceCategories, ProductCategories, Bookings, Purchases, WalletTransactions, Blogs, ContactMessages
- Relationships: Many-to-one from bookings/purchases to users/services/products; many-to-one from services/products/blogs to users; many-to-many-like behavior through arrays in blogs

### Deployment
- Frontend Hosting: Not configured in the repository; typically Vercel or Netlify
- Backend Hosting: Not configured in the repository; typically Render, Railway, or similar
- Database Hosting: MongoDB Atlas is the natural choice
- Environment Variables: MONGO_URI, PORT, JWT_SECRET, RESEND_API_KEY, RAZORPAY_KEY_ID, RAZORPAY_KEY_SECRET, VITE_API_URL

---

## 3. Folder Structure

### Root
- backend/: server-side application
- frontend/: client-side application

### backend/
- controllers/: request handlers for users, services, products, purchases, blogs, wallet, payments, and contact
- models/: Mongoose schemas for all major data entities
- routes/: Express route definitions for each feature area
- middleware/: authentication, authorization, upload, and Cloudinary logic
- config/: Firebase admin initialization
- utils/: helper modules such as Cloudinary configuration
- uploads/: local storage folder for uploaded files
- scripts/: data and maintenance scripts

### frontend/
- src/: main app source
- src/components/: reusable UI components like Navbar, ProductCard, ServiceCard, WalletModal
- src/pages/: route-based pages such as Home, Services, Products, Login, Register, AdminDashboard, Wallet
- src/context/: React context providers, especially AuthContext
- src/config/: Firebase configuration
- src/utils/: shared API client

---

## 4. Complete Project Flow

1. User opens the website
2. React loads the app through Vite
3. The router decides which page to render
4. Protected routes check whether the user has a valid session
5. If the user is authenticated, the page requests data from the API
6. The frontend sends requests to Express routes
7. Middleware runs first for authentication and authorization
8. Controllers process business logic
9. Mongoose interacts with MongoDB
10. The backend returns JSON responses
11. The frontend updates React state
12. The UI re-renders with new data

### Example Flow: Buying a Product
- User clicks “Buy” on a product page
- Frontend sends a request to the purchases API
- Backend validates the wallet balance and product existence
- The system creates a purchase record and updates wallet state
- The UI shows a success page and updated history

---

## 5. Authentication Flow

### Registration
- The user enters name, email, password, and optional phone/company information
- The backend creates a user record and sends a 6-digit OTP to the email
- The user must verify the OTP before full activation

### Login
- The user submits email and password
- Backend checks the stored hash using bcrypt
- If valid, the server generates a JWT

### JWT Generation
- JWTs are created with jsonwebtoken using the user ID and a secret stored in environment variables
- They are returned to the frontend for subsequent authenticated requests

### Password Hashing
- Passwords are hashed with bcryptjs before being stored

### Token Verification
- The backend verifies JWTs in the auth middleware
- Invalid or missing tokens return 401 responses

### Protected Routes
- Routes such as profile, services, products, purchases, wallet, and admin pages require a valid token

### Logout
- The frontend clears the stored token and user state from localStorage

### Role-Based Access
- Roles include user, vendor, and admin
- Admin access is enforced by the admin middleware
- Vendor access requires the vendor role and approval flag

---

## 6. Database Design

### 1. User
Purpose: Stores account information, roles, wallet balance, verification state, and profile details.

Fields:
- name
- email
- phone
- password
- role
- companyName
- businessAddress
- wallet
- profileImage
- isApproved
- isEmailVerified
- otp, otpExpires
- notificationPreferences

Relations:
- One user can own many services, products, blogs, bookings, and purchases

Indexes:
- unique email and phone where applicable
- unique user_uni_id

Example Document:
```json
{
  "name": "Aarav",
  "email": "aarav@example.com",
  "role": "vendor",
  "wallet": 1000,
  "isApproved": true
}
```

### 2. ServiceCategory
Purpose: Groups services into categories.

Fields:
- name
- image

Relations:
- Each service belongs to one category

Example Document:
```json
{
  "name": "Cleaning",
  "image": "https://..."
}
```

### 3. ProductCategory
Purpose: Groups products into categories.

Fields:
- name
- image

Relations:
- Each product belongs to one category

### 4. Service
Purpose: Represents a service offered by a vendor.

Fields:
- title
- description
- price
- image
- category
- vendor
- reviews
- uni_id

Relations:
- Belongs to one category and one vendor
- Has many bookings

### 5. Product
Purpose: Represents a product sold by a vendor.

Fields:
- title
- description
- price
- image
- category
- vendor
- reviews
- uni_id

Relations:
- Belongs to one category and one vendor
- Has many purchases

### 6. Booking
Purpose: Stores service bookings made by users.

Fields:
- user
- service
- date
- time
- address
- pincode
- details
- totalAmount
- status
- paymentMethod

Relations:
- Links a user to a service

### 7. Purchase
Purpose: Stores completed product purchases.

Fields:
- user
- product
- category
- date
- address
- pincode
- details
- totalAmount
- status

Relations:
- Links a user to a product and category

### 8. WalletTransaction
Purpose: Tracks wallet deposits, purchases, bookings, and refunds.

Fields:
- user
- type
- amount
- balanceAfter
- description

Relations:
- Every transaction belongs to one user

### 9. Blog
Purpose: Stores vendor/admin content posts.

Fields:
- title
- content
- image
- author
- likes
- comments
- uni_id

Relations:
- Belongs to one author
- Users can like and comment

### 10. ContactMessage
Purpose: Stores messages submitted through the contact form.

Fields:
- name
- email
- message

### 11. Video (scaffold)
Purpose: Present in the codebase as a model and page, but the current UI uses static sample videos rather than live backend data.

---

## 7. API Documentation

| Method | Endpoint | Purpose | Auth Required | Request Body | Response | Status Codes | Example |
|---|---|---|---|---|---|---|---|
| POST | /api/users/register | Create a new account and send OTP | No | name, email, password, role, companyName, businessAddress, phone | Success message and OTP trigger | 201, 400, 500 | Register as a user/vendor |
| POST | /api/users/login | Sign in with email/password | No | email, password | JWT and user object | 200, 400, 500 | Login to the dashboard |
| POST | /api/users/firebase-auth | Sign in using Firebase Google auth | No | idToken, userData | JWT and user object | 200, 401, 500 | Google login |
| POST | /api/users/verify-email | Verify OTP | No | email, otp | JWT and user object | 200, 400, 404 | Complete signup |
| POST | /api/users/resend-otp | Resend OTP | No | email | Success message | 200, 404 | Resend verification code |
| GET | /api/users/profile | Get logged-in user profile | Yes | None | User document | 200, 401 | Fetch profile |
| PUT | /api/users/profile | Update profile | Yes | name, email, password, profileImage | Updated user | 200, 404, 500 | Edit profile |
| GET | /api/services | List services | Yes | Optional query: vendor | Array of services | 200 | Browse services |
| POST | /api/services/:id/use | Book a service | Yes | date, time, address, pincode, details | Booking info and wallet update | 201, 400, 404 | Book a service |
| GET | /api/products | List products | Yes | Optional query: vendor | Array of products | 200 | Browse products |
| POST | /api/purchases/buy | Purchase a product | Yes | productId, categoryId, date, address, pincode, details | Purchase summary | 201, 400, 404 | Buy a product |
| POST | /api/purchases/book | Book a service through purchase route | Yes | serviceId, date, time, address, pincode, details | Booking summary | 201, 400, 404 | Book via purchase route |
| POST | /api/purchases/razorpay/order | Create Razorpay order | Yes | amount | Razorpay order payload | 200, 500 | Start online payment |
| POST | /api/purchases/razorpay/verify | Verify Razorpay payment | Yes | payment metadata | Purchase/booking confirmation | 201, 400, 500 | Complete payment |
| POST | /api/wallet/topup | Add money to wallet | Yes | amount | Updated wallet | 200, 400 | Top up wallet |
| GET | /api/blogs | Get blogs | Yes | Optional query: vendor | Blog list | 200 | Read blogs |
| POST | /api/blogs/:id/like | Like or unlike a blog | Yes | None | Success message | 200, 404 | Like a blog |
| POST | /api/contact | Submit contact form | No | name, email, message | Confirmation message | 201, 400 | Contact support |

---

## 8. Feature Explanation

### User Authentication
Users can create accounts, verify email addresses, log in with email/password or Google, and stay authenticated across sessions.

### Service Catalog
Vendors can create services, assign categories, and users can browse them.

### Product Catalog
Products can be created and filtered by category and vendor.

### Wallet System
Users can add money to their wallet and use it for services/products. Wallet transactions are tracked.

### Booking and Purchase History
Users can review past bookings and purchases, while vendors and admins can view related records.

### Reviews
Both services and products support review submission and average rating calculation.

### Blogs
Admins/vendors can publish blog posts and users can like/comment.

### Contact Form
Users can send messages to support/admin.

### Admin Dashboard
Admins can create/edit/delete services, products, categories, blogs, and review vendor approvals.

### Vendor Dashboard
Vendors can manage their own content and view customer orders/bookings.

---

## 9. Third Party Services

### Cloudinary
Used for image uploads. The backend uploads files through Multer and stores them in Cloudinary, which makes media delivery easier and avoids local storage bloat.

### Firebase
Used for frontend Google login and backend Firebase Admin SDK authentication. This allows a smooth social sign-in experience and server-side token verification.

### Razorpay
Used for payment flow and wallet top-up verification. It powers secure payment handling for purchases and bookings.

### Resend
Used to send OTP emails during registration and verification.

### Twilio
Included in the backend dependencies; the codebase does not currently show active Twilio messaging flow, but it is available for future SMS-based features.

---

## 10. Security

### JWT
JWTs are issued on successful login and used to authenticate protected routes.

### bcrypt
Passwords are hashed before they are stored, preventing plain-text password storage.

### CORS
CORS is enabled to allow frontend requests to the backend.

### Helmet
Not currently implemented in the codebase.

### Rate Limiting
Not currently implemented.

### Input Validation
Basic validation is present in controllers (for example, required fields and wallet balance checks).

### Sanitization
There is no strong sanitization layer in the current implementation; this is an improvement area.

### Environment Variables
Sensitive values such as JWT secret and payment credentials should be managed through environment variables rather than hardcoded values.

---

## 11. Performance Optimizations

### Implemented
- Lazy-loaded route components in React to reduce initial bundle size
- Parallel data fetching on the Home page using Promise.all
- Cloudinary-hosted media reduces local server load
- Conditional rendering for loading and error states

### Not Yet Implemented
- Pagination
- Debouncing
- Memoization
- Advanced caching
- Server-side rendering

---

## 12. Error Handling

### Frontend
The React app shows loading, empty, and error states. API errors are surfaced to the user with friendly messages.

### Backend
Controllers use try/catch blocks and return meaningful status codes such as 400, 401, 403, 404, and 500.

### API
The frontend uses Axios and catches failed requests to avoid crashing the app.

### Database
MongoDB errors are caught and returned as server errors with a simple message.

---

## 13. Project Challenges

### Challenge 1: Role-Based Access
The app needed to support users, vendors, and admins while preventing unauthorized actions.

Solution: Custom middleware checks were added for auth, admin access, vendor access, and admin-or-vendor access.

### Challenge 2: Payment and Wallet Consistency
Purchases and bookings should deduct the correct amount and update wallet history accurately.

Solution: The backend uses centralized calculations with TDS and GST and records wallet transactions after each action.

### Challenge 3: Email Verification Flow
The app needed a secure onboarding experience for new users.

Solution: OTP generation and email sending via Resend were integrated into the registration and verification flow.

### Challenge 4: Media Uploads
Images needed to be uploaded and served without overloading the server.

Solution: Cloudinary integration was used with Multer.

---

## 14. Future Improvements

- Add real-time notifications
- Add search and filter enhancements
- Add pagination for large catalogs
- Add unit and integration tests
- Add rate limiting and request throttling
- Move secrets from code into environment variables
- Add proper analytics dashboards
- Implement a chat or support ticket system

---



### Project Overview
1. What problem does QuickHaat solve?
   Ideal answer: It provides a single platform for browsing services and products, completing transactions, and managing wallet-backed bookings and purchases.
2. Who are the main users of this project?
   Ideal answer: Customers, vendors, and admins.
3. What makes this project different from a simple e-commerce app?
   Ideal answer: It combines marketplace shopping, service booking, wallets, role-based dashboards, and content features like blogs.

### Frontend
4. What frontend stack is used here?
   Ideal answer: React with Vite, Tailwind CSS, React Router, Axios, and Firebase-based authentication.
5. Why is React Context used?
   Ideal answer: To share authentication state globally without adding heavy state-management libraries.
6. What is the purpose of React.lazy in this app?
   Ideal answer: It helps load pages on demand and improves initial app performance.

### Backend
7. What backend framework is used?
   Ideal answer: Express running on Node.js.
8. How are routes organized in this project?
   Ideal answer: Each feature area has its own route file such as userRoutes, serviceRoutes, productRoutes, and purchaseRoutes.
9. What is the role of controllers in this app?
   Ideal answer: Controllers contain business logic for requests such as authentication, buying products, booking services, and managing wallets.

### Database
10. Which database is used?
   Ideal answer: MongoDB with Mongoose.
11. What are the major collections?
   Ideal answer: Users, Services, Products, Bookings, Purchases, WalletTransactions, Blogs, ContactMessages, and categories.
12. How are relationships handled?
   Ideal answer: With object references such as user, service, product, category, and vendor.

### Authentication
13. How is login implemented?
   Ideal answer: The backend compares the submitted password with the stored bcrypt hash and, if valid, issues a JWT.
14. What is the role of JWT in this project?
   Ideal answer: It authenticates protected routes after login.
15. How do protected routes work?
   Ideal answer: The auth middleware verifies the token and attaches the user to the request before controller execution.

### Deployment
16. How would you deploy this project?
   Ideal answer: Frontend to Vercel/Netlify, backend to Render/Railway, and MongoDB Atlas for the database.
17. What environment variables are needed?
   Ideal answer: MongoDB URI, JWT secret, payment credentials, email API key, and frontend API URL.

### Performance
18. Which performance practices are already present?
   Ideal answer: Lazy-loaded pages, parallel data fetching, and Cloudinary-hosted media.
19. What performance improvements would you add next?
   Ideal answer: Pagination, search optimization, caching, and better bundle splitting.

### Security
20. How is password security handled?
   Ideal answer: Passwords are hashed using bcrypt before storage.
21. How are protected APIs secured?
   Ideal answer: They require a valid token and role-based middleware.
22. What security improvements would you suggest?
   Ideal answer: Rate limiting, input sanitization, stricter CORS policies, and moving secrets out of code.

### API
23. What is the difference between booking and purchase in this app?
   Ideal answer: Booking is for services, while purchase is for products.
24. How is the wallet involved in transactions?
   Ideal answer: The wallet is used to pay for bookings and products, and each transaction is recorded.
25. How does Razorpay fit into the architecture?
   Ideal answer: It enables online payment creation and verification for wallet top-up or transaction completion.

---

## 16. Explain This Project Like Interview

### 3-minute version
QuickHaat is a full-stack marketplace platform built with React on the frontend and Express + MongoDB on the backend. It allows users to browse services and products, book services, purchase products, and manage wallet balances. The app also supports vendor and admin dashboards, blogs, reviews, and secure authentication using JWT, bcrypt, and Firebase. I designed the system around role-based access so customers, vendors, and admins each have appropriate permissions. The project also integrates Cloudinary for file uploads and Razorpay for payments, which makes it a practical example of a production-style web application with both business logic and user-facing workflows.

### 1-minute version
QuickHaat is a multi-role marketplace app where users can buy services or products, manage a wallet, and view their booking history. The frontend is built with React and Vite, while the backend uses Express and MongoDB. It includes authentication, role-based access, Cloudinary uploads, Razorpay payments, and admin/vendor dashboards.

### 30-second HR version
QuickHaat is a full-stack marketplace platform that helps users discover services, make purchases, manage digital wallets, and interact with vendors and admins in a secure and organized way. It is built using modern web technologies and demonstrates both frontend and backend engineering skills.

---

## 17. README.md

The repository now includes a professional README at the project root with:
- project overview,
- feature highlights,
- tech stack,
- architecture overview,
- folder structure,
- installation instructions,
- environment variables,
- how to run the app,
- API overview,
- screenshots placeholder,
- future scope,
- author and contribution guidance.

---






## 20. Interview Cheat Sheet

- Project type: Full-stack marketplace app
- Frontend: React + Vite + Tailwind CSS + React Router
- Backend: Node.js + Express + MongoDB + Mongoose
- Auth: JWT + bcrypt + Firebase Google auth + email OTP
- Payments: Razorpay + wallet system
- Media: Cloudinary uploads
- Roles: user, vendor, admin
- Core modules: services, products, bookings, purchases, blogs, wallet, contact
- Strengths: role-based access, multi-feature workflow, modern stack, modular backend
- Improvement areas: rate limiting, pagination, tests, stronger validation

---

## Summary
QuickHaat is a strong example of a full-stack application that combines authentication, role-based access, e-commerce-style workflows, wallet logic, and content management. It is suitable for demonstrating both technical implementation skills and product thinking during interviews.
