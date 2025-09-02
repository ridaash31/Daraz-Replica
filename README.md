DARAZ REPLICA - VUE.JS E-COMMERCE APPLICATION
===============================================

A modern, responsive e-commerce platform built with Vue.js 3, featuring a beautiful UI design inspired by Daraz.

FEATURES
--------
✅ Modern Vue.js 3 with Composition API
✅ Responsive design with Tailwind CSS
✅ 50+ products across 10 categories
✅ Shopping cart functionality
✅ Product search and filtering
✅ Category browsing with filters
✅ Product detail pages
✅ User authentication (Login/Register)
✅ Checkout process
✅ User profile management
✅ Beautiful animations and transitions
✅ Mobile-friendly design

TECHNOLOGY STACK
----------------
• Vue.js 3.3.4
• Vue Router 4.2.4
• Pinia 2.1.6 (State Management)
• Vite 4.4.5 (Build Tool)
• Tailwind CSS 3.3.3 (Styling)
• Font Awesome 6.4.0 (Icons)
• Google Fonts (Inter)

PREREQUISITES
-------------
Before running this application, make sure you have the following installed:

1. Node.js (version 16 or higher)
   - Download from: https://nodejs.org/
   - Verify installation: node --version

2. npm (comes with Node.js)
   - Verify installation: npm --version

INSTALLATION & SETUP
--------------------

Step 1: Install Node.js and npm
- Download and install Node.js from https://nodejs.org/
- This will automatically install npm as well

Step 2: Navigate to the project directory
- Open Command Prompt (Windows) or Terminal (Mac/Linux)
- Navigate to the daraz-replica folder:
  cd C:\Users\hp\daraz-replica

Step 3: Install dependencies
- Run the following command to install all required packages:
  npm install

Step 4: Start the development server
- Run the following command to start the application:
  npm run dev

Step 5: Open the application
- The application will automatically open in your default browser
- If it doesn't open automatically, go to: http://localhost:3000

AVAILABLE SCRIPTS
-----------------
• npm run dev     - Start development server
• npm run build   - Build for production
• npm run preview - Preview production build

PROJECT STRUCTURE
-----------------
daraz-replica/
├── src/
│   ├── components/     # Reusable Vue components
│   ├── views/         # Page components
│   ├── stores/        # Pinia state management
│   ├── router/        # Vue Router configuration
│   ├── assets/        # Static assets
│   ├── App.vue        # Main app component
│   ├── main.js        # Application entry point
│   └── style.css      # Global styles
├── public/            # Public assets
├── index.html         # HTML template
├── package.json       # Dependencies and scripts
├── vite.config.js     # Vite configuration
├── tailwind.config.js # Tailwind CSS configuration
└── postcss.config.js  # PostCSS configuration

FEATURES OVERVIEW
-----------------

1. HOME PAGE
   - Hero section with call-to-action
   - Featured products showcase
   - Category navigation
   - Special offers section

2. PRODUCT CATALOG
   - 50+ products across 10 categories:
     • Electronics (iPhone, Samsung, MacBook, etc.)
     • Fashion (Nike, Adidas, Ray-Ban, etc.)
     • Home & Garden (Instant Pot, Dyson, etc.)
     • Sports & Outdoors (GoPro, Patagonia, etc.)
     • Books & Media (Kindle, Sony, etc.)
     • Beauty & Personal Care (Dyson, Oral-B, etc.)
     • Toys & Games (LEGO, Nintendo, PlayStation, etc.)
     • Health & Wellness (Apple Watch, Peloton, etc.)
     • Automotive (Dash Cam, Jump Starter, etc.)
     • Pet Supplies (Furbo, Automatic Feeder, etc.)

3. PRODUCT FEATURES
   - Product images with hover effects
   - Price with discount badges
   - Star ratings and reviews
   - Add to cart functionality
   - Product descriptions
   - Related products

4. SHOPPING CART
   - Add/remove items
   - Quantity adjustment
   - Price calculation with tax
   - Order summary
   - Proceed to checkout

5. SEARCH & FILTERS
   - Product search functionality
   - Category filtering
   - Price range filtering
   - Rating filtering
   - Sort by price, rating, name

6. USER ACCOUNT
   - User registration
   - User login
   - Profile management
   - Order history

7. CHECKOUT PROCESS
   - Shipping information form
   - Payment information form
   - Order summary
   - Order confirmation

DESIGN FEATURES
---------------
• Modern, clean UI design
• Responsive layout for all devices
• Smooth animations and transitions
• Beautiful color scheme (Orange primary theme)
• Professional typography (Inter font)
• Card-based product layout
• Hover effects and micro-interactions
• Loading states and feedback
• Accessible design elements

BROWSER COMPATIBILITY
---------------------
• Chrome (recommended)
• Firefox
• Safari
• Edge

TROUBLESHOOTING
---------------

Issue: "node is not recognized"
Solution: Install Node.js from https://nodejs.org/

Issue: "npm is not recognized"
Solution: Node.js installation includes npm. Restart your terminal after installation.

Issue: Port 3000 is already in use
Solution: The application will automatically use the next available port (3001, 3002, etc.)

Issue: Dependencies installation fails
Solution: 
1. Clear npm cache: npm cache clean --force
2. Delete node_modules folder and package-lock.json
3. Run npm install again

Issue: Application doesn't load
Solution:
1. Check if the development server is running
2. Verify the correct URL in browser
3. Check browser console for errors

CUSTOMIZATION
-------------
• Colors: Modify tailwind.config.js for theme colors
• Products: Add/edit products in src/stores/products.js
• Styling: Modify src/style.css for custom styles
• Components: Edit components in src/components/
• Pages: Modify views in src/views/

SUPPORT
-------
For any issues or questions:
1. Check the troubleshooting section above
2. Verify all prerequisites are installed
3. Ensure you're in the correct directory
4. Check the browser console for error messages

ENJOY SHOPPING! 🛒✨
==================== 
