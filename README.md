# E-Commerce Platform

A full-stack e-commerce platform built with React, Node.js, and MongoDB.

## 🚀 Features

- **Frontend**: Modern React application with Tailwind CSS
- **Backend**: Node.js/Express.js REST API
- **Database**: MongoDB with Mongoose ODM
- **Authentication**: JWT-based user authentication
- **Admin Panel**: Complete admin dashboard for product management
- **Image Upload**: Cloudinary integration for product images
- **Shopping Cart**: Full cart functionality
- **Order Management**: Complete order processing system

## 📁 Project Structure

```
├── frontend/          # React frontend application
├── backend/           # Node.js backend API
├── admin/             # Admin panel application
└── README.md
```

## 🛠️ Tech Stack

### Frontend
- React 18
- Vite
- Tailwind CSS
- Context API for state management

### Backend
- Node.js
- Express.js
- MongoDB with Mongoose
- JWT Authentication
- Multer for file uploads
- Cloudinary for image storage

### Admin Panel
- React-based admin dashboard
- Product management
- Order management
- User management

## 🚀 Getting Started

### Prerequisites
- Node.js (v16 or higher)
- MongoDB
- Cloudinary account

### Installation

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd ecommerce-platform
   ```

2. **Install dependencies for all applications**
   ```bash
   # Install backend dependencies
   cd backend
   npm install
   
   # Install frontend dependencies
   cd ../frontend
   npm install
   
   # Install admin panel dependencies
   cd ../admin
   npm install
   ```

3. **Environment Setup**
   
   Create `.env` files in the backend directory:
   ```env
   MONGODB_URI=your_mongodb_connection_string
   JWT_SECRET=your_jwt_secret
   CLOUDINARY_CLOUD_NAME=your_cloudinary_name
   CLOUDINARY_API_KEY=your_cloudinary_api_key
   CLOUDINARY_API_SECRET=your_cloudinary_api_secret
   PORT=5000
   ```

4. **Start the applications**
   ```bash
   # Start backend (from backend directory)
   npm start
   
   # Start frontend (from frontend directory)
   npm run dev
   
   # Start admin panel (from admin directory)
   npm run dev
   ```

## 🌐 API Endpoints

### Authentication
- `POST /api/users/register` - User registration
- `POST /api/users/login` - User login
- `GET /api/users/profile` - Get user profile

### Products
- `GET /api/products` - Get all products
- `GET /api/products/:id` - Get product by ID
- `POST /api/products` - Create product (admin only)
- `PUT /api/products/:id` - Update product (admin only)
- `DELETE /api/products/:id` - Delete product (admin only)

### Orders
- `POST /api/orders` - Create order
- `GET /api/orders` - Get user orders
- `GET /api/orders/:id` - Get order by ID

### Cart
- `POST /api/cart/add` - Add item to cart
- `GET /api/cart` - Get cart items
- `DELETE /api/cart/:id` - Remove item from cart

## 🚀 Deployment

### Frontend Deployment (Vercel/Netlify)
1. Build the frontend: `npm run build`
2. Deploy the `dist` folder to Vercel or Netlify

### Backend Deployment (Vercel/Railway/Render)
1. The backend is already configured for Vercel deployment
2. Set environment variables in your hosting platform
3. Deploy using the platform's Git integration

### Admin Panel Deployment
1. Build the admin panel: `npm run build`
2. Deploy the `dist` folder to your preferred hosting platform

## 📱 Features

- **Responsive Design**: Mobile-first approach
- **Product Catalog**: Browse and search products
- **Shopping Cart**: Add/remove items, quantity management
- **User Authentication**: Secure login/registration
- **Order Management**: Complete order processing
- **Admin Dashboard**: Full administrative control
- **Image Management**: Cloudinary integration
- **Search & Filter**: Advanced product search

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License.

## 📞 Support

For support, email support@yourdomain.com or create an issue in this repository.

## 🔗 Links

- [Live Demo](your-demo-link)
- [Backend API](your-api-link)
- [Admin Panel](your-admin-link)
