<p align="center">
  <a href="https://www.youtube.com/watch?v=WTi2i2wHPt0"><img src="docs/readme/banner.webp" alt="Shop on Vue and Firestore: a product page and a brand page" width="100%"></a>
</p>

<p align="center">
  <img src="docs/assets/logo.svg" width="96" alt="Shop logo">
</p>

# Shop-Vue-Firestore-Demo

> 🚀 **Modern E-Commerce Platform with Firebase** - A complete online store on Vue 3 and Firestore, without a backend of its own

![Vue.js](https://img.shields.io/badge/Vue.js-3-4FC08D?logo=vuedotjs&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-13-FFCA28?logo=firebase&logoColor=black)
![Firestore](https://img.shields.io/badge/Firestore-NoSQL-FFA000?logo=firebase&logoColor=black)
![Pinia](https://img.shields.io/badge/Pinia-2-FFD859?logo=vuedotjs&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-5-444444?logo=vite&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

**Video:** [youtube.com/watch?v=WTi2i2wHPt0](https://www.youtube.com/watch?v=WTi2i2wHPt0) · **Documentation:** [PDF](docs/Documentation.pdf) · [presentation](docs/Presentation.pdf)

## 📋 Description

Welcome to the **Shop-Vue-Firestore-Demo** repository! This modern, responsive e-commerce application demonstrates a complete shop system built with Vue 3 and Firebase Firestore. The platform features comprehensive product management, user and admin panels, shopping cart functionality, checkout processes, newsletter subscription, and contact forms—all powered by Firestore as the data store.

Built using a professional W3Schools template and enhanced with Vue 3's Composition API and Pinia state management, this project showcases best practices in modern frontend development, cloud database integration, and a serverless e-commerce implementation. The original template can be viewed at [W3Schools Clothing Store Template](https://www.w3schools.com/w3css/tryw3css_templates_clothing_store.htm).

![Home page of the shop with the category menu and the product grid](docs/img/app.png)

## 📁 Repository Structure

```
Shop-Vue-Firestore-Demo/
├── 📁 src/
│   ├── 🖼️ assets/                       # Product images and logo
│   │   └── styles/                     # CSS stylesheets
│   ├── ⚛️ layouts/
│   │   ├── 🧭 Navbar.vue               # Navigation component
│   │   ├── Sidebar.vue                 # Categories and brands
│   │   ├── 📦 MainSection.vue          # Banner, search and product cards
│   │   └── Footer.vue                  # Newsletter and contact form
│   ├── 📄 views/
│   │   ├── 🏠 HomeView.vue             # Homepage
│   │   ├── 🛍️ CartView.vue             # Shopping cart page
│   │   ├── 📦 ProductDetailView.vue    # Product details
│   │   ├── 🏷️ CategoryView.vue         # Category listings
│   │   ├── 🏢 BrandView.vue            # Brand listings
│   │   ├── AboutView.vue, ContactView.vue, HelpView.vue, SupportView.vue, ErrorView.vue
│   │   ├── components/
│   │   │   └── 💳 Checkout.vue         # Checkout form component
│   │   └── 🔐 Auth/
│   │       ├── LoginView.vue           # User login
│   │       ├── RegisterView.vue        # User registration
│   │       ├── PanelView.vue           # Admin/User panel
│   │       └── SettingsView.vue        # User settings
│   ├── 🔥 firebase.js                  # Firebase configuration
│   ├── 🔀 router/
│   │   └── index.js                    # Vue Router setup
│   ├── 🗂️ stores/
│   │   └── auth.js                     # Pinia auth store
│   ├── 💻 App.vue                      # Main application component
│   └── 🚀 main.js                      # Vue entry point
├── 📁 database/                        # Sample data JSON files
│   ├── 👥 users.json
│   ├── 📦 products.json
│   ├── 🔗 user_product.json
│   ├── 💰 purchases.json
│   ├── 📮 shipping_details.json
│   ├── 🧾 invoice_details.json
│   ├── 💳 payment_details.json
│   ├── 📧 newsletter.json
│   ├── 💬 contact_messages.json
│   └── 🔐 rules.txt                    # Firestore security rules
├── 📥 importData.js                    # Loads the JSON files into Firestore
├── 📁 docs/                            # Documentation, presentation
│   └── img/                            # Screenshots of every view and of the Firebase setup
├── 📁 public/                          # Static public assets
├── 📁 .tools/docker/                   # Docker setup
├── 📦 package.json                     # Node.js dependencies
├── ⚙️ vite.config.js                   # Vite configuration
└── 📖 README.md                        # Project documentation
```

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/dawidolko/Shop-Vue-Firestore-Demo.git
cd Shop-Vue-Firestore-Demo
```

### 2. Install Dependencies

```bash
npm install
```

or

```bash
yarn install
```

### 3. Firebase Configuration

#### Create Firebase Project:

1. Go to the [Firebase Console](https://console.firebase.google.com/)
2. Create a new project
3. Enable **Firestore Database** under _Build → Firestore Database_
4. Enable the **Email/Password** provider under _Build → Authentication_

#### Configure Firebase:

Copy your Firebase config credentials into `src/firebase.js`:

```javascript
const firebaseConfig = {
  apiKey: "your-api-key",
  authDomain: "your-project.firebaseapp.com",
  projectId: "your-project-id",
  storageBucket: "your-project.appspot.com",
  messagingSenderId: "your-sender-id",
  appId: "your-app-id",
};
```

#### Set Firestore Security Rules:

Publish the security rules in the console (Firestore Database → Rules). Without them everybody can read the orders and addresses. The rules used by the project are in [`database/rules.txt`](database/rules.txt): everyone may read, only signed-in users may write, and a user document may only be written by its owner. Paste them into the _Rules_ tab of Firestore.

### 4. Import Sample Data (Optional)

Use the JSON files in the `database/` directory to populate your Firestore with initial data. The import script is ready: download a service account key from the Firebase console (_Project settings → Service accounts_), save it as `serviceAccountKey.json` in the project root (never commit it), then run:

```bash
node importData.js
```

### 5. Start Development Server

```bash
npm run dev
```

or

```bash
yarn dev
```

- Access the application at [http://localhost:5173/](http://localhost:5173/)

Other commands: `npm run build` creates the production build and `npm run preview` serves it locally. A Docker setup is described in [.tools/docker](.tools/docker/README.md) (in Polish).

## ⚙️ System Requirements

### **Essential Tools:**

- **Node.js** (version 20 or higher)
- **npm** or **yarn** package manager
- **Firebase Account** (free tier available)
- **Modern Web Browser** (Chrome, Firefox, Safari, Edge)
- **Git** for version control

### **Development Environment:**

- **Vue.js 3** with Composition API
- **Vite** for fast development and building
- **Code Editor** (VS Code, WebStorm, Sublime Text)
- **Firebase CLI** (optional, for deployment)

### **Firebase Services:**

- **Firebase Authentication** for user management
- **Cloud Firestore** for NoSQL database
- **Firebase Hosting** (optional, for deployment)

### **Recommended Extensions:**

- **Volar** for Vue 3 support in VS Code
- **Firebase Explorer** for VS Code
- **ESLint** for JavaScript code quality
- **Prettier** for code formatting
- **Vue DevTools** browser extension

### **Frontend Stack:**

- **Vue 3** - Progressive JavaScript framework
- **Pinia** - State management library
- **Vue Router** - Client-side routing
- **Vite** - Next generation build tool
- **W3.CSS** - Responsive CSS framework
- **Tailwind CSS** and **Sass** - Additional styling

## ✨ Key Features

### **🛍️ Product Management**

- Dynamic product listing from Firestore
- Product categories and brand filtering
- Detailed product pages with descriptions
- Product images and pricing information
- Stock level of every product, edited in the admin panel
- Product search on the homepage

### **🛒 Shopping Cart System**

- Add/remove products from cart
- Cart persistence for guests (in the browser) and logged-in users (in Firestore)
- Real-time price calculations
- Quantity management
- Cart summary with totals

### **💳 Checkout Process**

- Multi-step checkout flow
- Shipping information collection
- Invoice details form
- Payment details capture (a demonstration, no payment is taken)
- Order confirmation and summary

### **👤 User Panel**

- View purchase history grouped by date
- Access shipping details for orders
- Manage personal information
- Purchase date, quantity and price of every order
- User settings: change of name

### **⚙️ Admin Panel (role_id = 1)**

- **Product Management:**
  - Add new products with complete details
  - Edit existing product information
  - Delete products from inventory
  - Pagination: 10 products per page
  - Real-time product updates

- **Contact Messages:**
  - View customer inquiries from contact form
  - Customer communication kept in one collection

### **📧 Newsletter & Contact**

- Footer newsletter subscription form
- Contact form for customer support
- Data stored in dedicated Firestore collections
- Confirmation message after sending

### **🔐 Authentication System**

- User registration with validation
- Secure login functionality
- Role-based access control (user/admin)
- Session management with Firebase Auth
- Protected routes and components

### **📱 Responsive Design**

- Mobile-first W3.CSS template
- Fully responsive across all devices
- Touch-friendly interface
- Optimized for various screen sizes

## 🛠️ Technologies Used

- **Vue 3** - Modern progressive JavaScript framework
- **Firebase Firestore** - NoSQL cloud database
- **Vite** - Fast build tool and development server
- **Pinia** - Official state management for Vue 3
- **Vue Router** - Official routing library
- **Firebase Authentication** - User authentication service
- **W3.CSS** - Responsive CSS framework
- **JavaScript (ES6+)** - Modern JavaScript features
- **NPM** - Package management

## 🔥 Firebase Setup

### Required Firestore Collections

Create the following collections in your Firestore database:

- **products** - Product catalog data
- **purchases** - Order records
- **shipping_details** - Shipping information
- **invoice_details** - Invoice data
- **payment_details** - Sample data only; the shop never stores card details and the rules keep it closed
- **newsletter** - Newsletter subscriptions
- **contact_messages** - Customer inquiries
- **user_product** - Shopping carts of logged-in users
- **users** - User account data

![Firebase console with the nine Firestore collections of the shop](docs/img/firebase.png)

### Data Import

Use the JSON files in the `database/` directory to populate your Firestore collections:

- `users.json`
- `products.json`
- `user_product.json`
- `purchases.json`
- `shipping_details.json`
- `invoice_details.json`
- `payment_details.json`
- `newsletter.json`
- `contact_messages.json`

The script `importData.js` in the project root imports all of them into Firestore, as described in [Import Sample Data](#4-import-sample-data-optional).

## 📖 Usage Guide

### **For Customers**

#### Product Browsing:

- Browse product catalog by categories or brands
- View detailed product information
- Search products by name

#### Shopping:

- Add products to cart from listings or detail pages
- Manage cart items (update quantities, remove items)
- Proceed through checkout process

#### Checkout:

1. Review cart items and totals
2. Enter shipping information
3. Provide invoice details
4. Complete payment information
5. Confirm and place order

#### User Account:

- View purchase history grouped by date
- Access shipping details for each order
- Manage account settings

### **For Administrators**

#### Admin Panel Access:

Log in with admin credentials (role_id = 1) to access administrative features.

#### Product Management:

- **Add Products:** Fill out product form with title, thumbnail, price, and stock
- **Edit Products:** Modify existing product information
- **Delete Products:** Remove products from inventory
- **Pagination:** Navigate through products (10 per page)

#### Customer Communication:

- View contact form submissions
- Monitor customer inquiries
- Newsletter subscriptions are collected in the `newsletter` collection

To make an account an administrator, set `role_id` to `1` in its document in the `users` collection.

## 🖼️ Screenshots

| Homepage | Product list |
| -------- | ------------ |
| ![Homepage with the New arrivals banner](docs/img/main1.png) | ![Product grid with search and the add to cart button](docs/img/main.png) |

| Category | Brand |
| -------- | ----- |
| ![Laptops category with five products](docs/img/category.png) | ![Products of the Apple brand](docs/img/brands.png) |

| Product details | Cart |
| --------------- | ---- |
| ![Product page of a laptop with price, discount and quantity](docs/img/details.png) | ![Cart with one product, its quantity and the total](docs/img/cart.png) |

| Login | Registration |
| ----- | ------------ |
| ![Login form](docs/img/login.png) | ![Registration form](docs/img/register.png) |

| User panel | Admin panel: new product |
| ---------- | ------------------------ |
| ![User panel with purchases grouped by day](docs/img/panelclient.png) | ![Admin panel with the form for adding a product](docs/img/paneladmin1.png) |

| Admin panel: product list | Help and FAQ |
| ------------------------- | ------------ |
| ![Admin panel with the paginated product table](docs/img/paneladmin2.png) | ![Help page with frequently asked questions](docs/img/help.png) |

| Support | Newsletter and contact |
| ------- | ---------------------- |
| ![Support page with contact details and guides](docs/img/support.png) | ![Footer with the newsletter and the contact form](docs/img/footer.png) |

## 🎬 Demo

[![Watch the demo of the shop on YouTube](https://img.youtube.com/vi/WTi2i2wHPt0/hqdefault.jpg)](https://www.youtube.com/watch?v=WTi2i2wHPt0)

## 🤝 Contributing

Contributions are highly welcomed! Here's how you can help:

- 🐛 **Report bugs** - Found an issue? Let us know!
- 💡 **Suggest improvements** - Have ideas for better features?
- 🔧 **Submit pull requests** - Share your enhancements and solutions
- 📖 **Improve documentation** - Help make the project clearer

Feel free to open issues or reach out through GitHub for any questions or suggestions.

## 👨‍💻 Author

Created by **Dawid Olko** - Part of the Vue.js and Firebase development series.

## ♿ Accessibility

An accessibility panel in the corner of every page changes text size, contrast, font and motion, and remembers the choice on the device. It sits on top of the markup and does not replace accessible markup.

## ❤️ Support

Like the project? You can support it with [GitHub Sponsors](https://github.com/sponsors/dawidolko) or [Buy Coffee](https://buycoffee.to/dawidolko).

## 📄 License

This project is open source and available under the [MIT License](LICENSE). Images keep their own terms, listed in [CREDITS.md](CREDITS.md).
