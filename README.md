# FashionHub – E-Commerce Web Application

## About the Project

FashionHub is a web-based e-commerce application developed using Laravel, PHP, JavaScript, and MySQL. It provides users with an online shopping experience where they can browse products, explore categories, manage their accounts, and complete their purchases.

The application includes both customer-facing shopping features and an admin panel for managing the platform.

## Features

### User Features
- **User Authentication:** Register, log in, and manage user accounts.
- **Product Categories:** Browse products organized into different categories.
- **Product Search:** Search for products by name.
- **Product Filtering:** Filter products to find items more easily.
- **Shopping Cart:** Add, remove, and manage products in the cart.
- **Favorites:** Save products to a favorites list.
- **Order Management:** Place orders and view order information.
- **Payment Information:** Enter and manage card information during checkout.

### Admin Panel
- **Product Management:** Manage products listed on the platform.
- **Category Management:** Organize and manage product categories.
- **Order Management:** View and manage customer orders.
- **Admin Dashboard:** Manage the e-commerce platform through an administrative interface.

## Technologies

- Laravel
- PHP
- JavaScript
- MySQL
- HTML
- CSS

## Getting Started

### Prerequisites

Make sure you have the following installed:

- PHP
- Composer
- MySQL
- Node.js and npm
- XAMPP or another local development environment

### Installation

1. Clone the repository:

   ```bash
   git clone (https://github.com/ece135/LaravelProject.git)
   ```

2. Navigate to the project directory:

   ```bash
   cd FashionHub
   ```

3. Install PHP dependencies:

   ```bash
   composer install
   ```

4. Install frontend dependencies:

   ```bash
   npm install
   ```

5. Create your environment file:

   ```bash
   cp .env.example .env
   ```

6. Generate the application key:

   ```bash
   php artisan key:generate
   ```

7. Configure your database connection in the `.env` file.

8. Run database migrations:

   ```bash
   php artisan migrate
   ```

9. Start the development server:

   ```bash
   php artisan serve
   ```

10. If frontend assets need to be compiled, run:

   ```bash
   npm run dev
   ```

Open the local URL shown in the terminal to access the application.
