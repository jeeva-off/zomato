# Zomato-like Food Delivery Web App

A full-stack food delivery web application similar to Zomato, built with React, Node.js, Express, and MongoDB.

## Features

### Frontend (React + Tailwind CSS)
- Home page showing restaurants and food items
- Search bar to find restaurants or dishes by name, cuisine, or location
- Restaurant detail page with menu, ratings, reviews, and order button
- User authentication pages (Login, Signup)
- Cart and Checkout pages
- Responsive design for mobile and desktop

### Backend (Node.js + Express)
- APIs for user authentication (JWT-based)
- APIs for restaurants, menus, search, and reviews
- Order API (add to cart, place order, track order)
- Secure routes for users and admins

### Database (MongoDB)
- User collection (name, email, password, address)
- Restaurant collection (name, location, cuisine, rating, menu items)
- Menu collection (dish name, price, category, restaurant ID)
- Order collection (user ID, items, total price, status)

### Extra Features
- Rating & Review system for restaurants
- Filter restaurants by cuisine, rating, and price
- Real-time order status updates using WebSockets
- Admin dashboard to add restaurants, menus, and manage orders

## Project Structure

```
zomato/
├── client/                 # React frontend
│   ├── public/             # Static assets
│   └── src/                # Source code
│       ├── components/     # React components
│       ├── pages/          # Page components
│       ├── assets/         # Images and other assets
│       ├── utils/          # Utility functions
│       ├── context/        # React context providers
│       ├── App.jsx         # Main app component
│       └── main.jsx        # Entry point
└── server/                 # Node.js backend
    ├── controllers/        # Request handlers
    ├── models/             # Mongoose models
    ├── routes/             # API routes
    ├── middleware/         # Custom middleware
    ├── config/             # Configuration files
    ├── utils/              # Utility functions
    └── index.js            # Entry point
```

## Setup Instructions

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (v4.4 or higher)
- npm or yarn

### Backend Setup

1. Navigate to the server directory:
   ```bash
   cd server
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file in the server directory with the following variables:
   ```env
   # Server Configuration
   PORT=5000
   NODE_ENV=development

   # MongoDB Configuration
   MONGODB_URI=mongodb://localhost:27017/zomato

   # JWT Configuration
   JWT_SECRET=your_jwt_secret_key_here
   JWT_EXPIRE=30d

   # Client URL
   CLIENT_URL=http://localhost:3000
   ```

4. Start the development server:
   ```bash
   npm run dev
   ```

### Frontend Setup

1. Navigate to the client directory:
   ```bash
   cd client
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```

### Database Setup

1. Make sure MongoDB is installed and running on your system.

2. Create a database named `zomato`:
   ```bash
   mongo
   use zomato
   ```

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register a new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current logged in user

### Restaurants
- `GET /api/restaurants` - Get all restaurants
- `GET /api/restaurants/:id` - Get single restaurant
- `POST /api/restaurants` - Create new restaurant (Admin only)
- `PUT /api/restaurants/:id` - Update restaurant (Admin only)
- `DELETE /api/restaurants/:id` - Delete restaurant (Admin only)

### Menu
- `GET /api/menu/restaurant/:restaurantId` - Get menu items for a restaurant
- `GET /api/menu/:id` - Get single menu item
- `POST /api/menu` - Create new menu item (Admin only)
- `PUT /api/menu/:id` - Update menu item (Admin only)
- `DELETE /api/menu/:id` - Delete menu item (Admin only)

### Orders
- `GET /api/orders` - Get all orders (Admin only)
- `GET /api/orders/myorders` - Get logged in user orders
- `GET /api/orders/:id` - Get single order
- `POST /api/orders` - Create new order
- `PUT /api/orders/:id/status` - Update order status (Admin only)

### Reviews
- `GET /api/reviews/restaurant/:restaurantId` - Get reviews for a restaurant
- `POST /api/reviews` - Create new review
- `PUT /api/reviews/:id` - Update review
- `DELETE /api/reviews/:id` - Delete review

## Deployment

### Backend Deployment
1. Choose a hosting platform (Render, Railway, Heroku, etc.)
2. Set environment variables in your hosting platform
3. Deploy the server directory

### Frontend Deployment
1. Choose a hosting platform (Vercel, Netlify, etc.)
2. Set environment variables if needed
3. Deploy the client directory

### Database Deployment
1. Use MongoDB Atlas for cloud database hosting
2. Update the MONGODB_URI in your environment variables

## Contributing
1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a pull request

## License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments
- [React](https://reactjs.org/)
- [Node.js](https://nodejs.org/)
- [Express](https://expressjs.com/)
- [MongoDB](https://www.mongodb.com/)
- [Tailwind CSS](https://tailwindcss.com/)