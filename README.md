# React Auth Cart App

A modern React.js application built with TypeScript and Tailwind CSS that demonstrates authentication flow, API integration, and state management using Context API.

## Features

- **Authentication System**: Login with hardcoded credentials (test@test.com / 123456)
- **Product Catalog**: Fetches products from FakeStore API and displays them in a responsive grid
- **Shopping Cart**: Add/remove products with quantity management
- **State Management**: Uses React Context API for authentication and cart state
- **Responsive Design**: Built with Tailwind CSS for modern, mobile-first design
- **TypeScript**: Full type safety throughout the application
- **Local Storage**: Persists login state and cart data

## Getting Started

### Prerequisites

- Node.js (version 14 or higher)
- npm or yarn

### Installation

1. Install dependencies:

```bash
npm install
```

2. Start the development server:

```bash
npm start
```

3. Open [http://localhost:3000](http://localhost:3000) to view it in the browser.

## Usage

1. **Login**: Use the credentials `test@test.com` / `123456` to access the application
2. **Browse Products**: View products fetched from the FakeStore API
3. **Add to Cart**: Click "Add to Cart" on any product
4. **View Cart**: Navigate to the cart page to see added items
5. **Manage Cart**: Update quantities or remove items from the cart
6. **Logout**: Use the logout button in the navbar

## Project Structure

```
src/
├── components/          # Reusable components
│   ├── Navbar.tsx      # Navigation bar with cart count
│   └── ProtectedRoute.tsx # Route protection component
├── contexts/           # React Context providers
│   ├── AuthContext.tsx # Authentication state management
│   └── CartContext.tsx # Shopping cart state management
├── pages/              # Page components
│   ├── LoginPage.tsx   # Login form
│   ├── ProductsPage.tsx # Product catalog
│   └── CartPage.tsx    # Shopping cart
├── types/              # TypeScript type definitions
│   └── index.ts        # Application types
├── App.tsx             # Main app component with routing
├── index.tsx           # Application entry point
└── index.css           # Global styles with Tailwind
```

## Technologies Used

- **React 18**: Modern React with hooks
- **TypeScript**: Type-safe JavaScript
- **React Router**: Client-side routing
- **Tailwind CSS**: Utility-first CSS framework
- **Context API**: State management
- **FakeStore API**: Product data source

## API Integration

The application integrates with the [FakeStore API](https://fakestoreapi.com/products) to fetch product data including:

- Product images
- Titles and descriptions
- Prices
- Categories
- Ratings

## State Management

- **Authentication State**: Managed by `AuthContext` with localStorage persistence
- **Cart State**: Managed by `CartContext` with localStorage persistence
- **Product Data**: Fetched from API and stored in component state

## Styling

The application uses Tailwind CSS for styling with:

- Responsive grid layouts
- Modern color scheme
- Hover effects and transitions
- Mobile-first design approach
- Custom utility classes for specific needs
