# 🌱 Subam Farms

> A role-based mobile commerce and order management application connecting sellers with Apartment Customers, Retailers, and Individual Buyers for seamless purchasing of fresh vegetables, groceries, and daily essentials.

---

## 📌 Overview

**Subam Farms** is a mobile commerce application developed to simplify the process of buying and selling fresh vegetables, groceries, and daily essentials.

The platform provides a centralized digital marketplace where sellers can manage available products, inventory, customer orders, payments, and subscriber notifications, while buyers can browse products, add items to their cart, complete checkout, and place orders through a mobile application.

The application supports **2 primary user roles** and **3 distinct buyer categories**, with customized registration and shopping workflows designed according to the requirements of each customer type.

Subam Farms is built using **React Native and Expo** for cross-platform mobile development, **Firebase Authentication** for secure user management, **Cloud Firestore** for cloud-based data storage, and **Razorpay** for digital payment integration.

---

# ✨ Key Features

## 👨‍🌾 Seller Module

The Seller Module provides centralized functionality for managing products, customers, orders, payments, and inventory.

### Product Management

* Add new vegetables, groceries, and daily essentials.
* Update existing product information.
* Manage product pricing.
* Maintain available stock quantities.
* Update product availability.
* Display products dynamically to registered buyers.
* Identify available and unavailable products.

### Inventory Management

* Maintain product stock information.
* Update inventory based on product availability.
* Prevent unavailable products from being purchased.
* Provide buyers with updated product information.

### Order Management

* View customer orders.
* Access complete order information.
* View customer and delivery details.
* Monitor order status.
* Manage the order fulfillment workflow.
* Track orders across different buyer categories.

### Payment Management

* View customer payment information.
* Monitor Razorpay transaction details.
* Associate payments with corresponding orders.
* Track payment and order statuses.

### Subscriber Notifications

* Notify registered customers when new products become available.
* Send stock availability updates.
* Communicate important product and ordering information.

### Daily Order Cutoff

The application implements a business-specific ordering workflow where customer orders close daily at:

**🕗 8:00 PM**

This functionality helps sellers organize inventory, consolidate customer orders, and efficiently manage the daily fulfillment process.

---

# 🛒 Buyer Module

The Buyer Module provides customers with a simple and intuitive mobile shopping experience.

Buyers can:

* Create an account.
* Log in securely.
* Browse available vegetables and groceries.
* View product information.
* Check product availability.
* Add products to the shopping cart.
* Update product quantities.
* Review cart items.
* Proceed to checkout.
* Make digital payments.
* Place orders.
* View order information.
* Receive product availability notifications.

---

# 👥 Buyer Categories

Subam Farms supports **3 different buyer categories**.

## 🏢 1. Apartment Customers

Apartment Customers are users purchasing products for delivery to residential apartment communities.

### Registration Information

* Full Name
* Email Address
* Phone Number
* Delivery Address
* Apartment Name
* Block Number
* Door Number

The customized apartment registration workflow enables accurate identification and delivery of orders within apartment communities.

---

## 🏪 2. Retailers

Retailers are business customers purchasing vegetables, groceries, or daily essentials through the application.

### Registration Information

* Full Name
* Email Address
* Phone Number
* Shop or Business Name
* Business Address
* Additional business information, if required

The retailer workflow is designed to support business-oriented purchasing and order management.

---

## 👤 3. Individual Buyers

Individual Buyers are regular customers purchasing products for personal or household requirements.

### Registration Information

* Full Name
* Email Address
* Phone Number
* Delivery Address

The individual buyer workflow provides a simple and streamlined registration and shopping experience.

---

# 🔄 Application Workflow

## Seller Workflow

```text
Seller Login
      │
      ▼
Seller Dashboard
      │
      ├───────────────┐
      │               │
      ▼               ▼
Product Management   Order Management
      │               │
      ▼               ▼
Add / Update Stock   View Customer Orders
      │               │
      ▼               ▼
Update Availability  Check Payment Status
      │               │
      ▼               ▼
Notify Subscribers   Process Orders
      │               │
      └───────┬───────┘
              │
              ▼
      Daily Order Fulfillment
```

## Buyer Workflow

```text
User Registration
        │
        ▼
Select Buyer Category
        │
        ├─────────────────┐
        │                 │
        ▼                 ▼
Apartment Customer    Retailer / Individual
        │                 │
        ▼                 ▼
Enter Specific        Enter Required
Registration Details  Customer Details
        │                 │
        └────────┬────────┘
                 │
                 ▼
              Login
                 │
                 ▼
         Browse Products
                 │
                 ▼
           Add to Cart
                 │
                 ▼
          Review Order
                 │
                 ▼
             Checkout
                 │
                 ▼
          Razorpay Payment
                 │
                 ▼
           Order Placed
                 │
                 ▼
        Order Confirmation
```

---

## 🛠️ Tech Stack

### 📱 Mobile Development

<p align="left">
  <img src="https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React Native" />
  <img src="https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white" alt="Expo" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
</p>

### 🔥 Backend & Database

<p align="left">
  <img src="https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase" />
  <img src="https://img.shields.io/badge/Firebase_Authentication-DD2C00?style=for-the-badge&logo=firebase&logoColor=white" alt="Firebase Authentication" />
  <img src="https://img.shields.io/badge/Cloud_Firestore-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Cloud Firestore" />
</p>

### 💳 Payment Integration

<p align="left">
  <img src="https://img.shields.io/badge/Razorpay-0C2451?style=for-the-badge&logo=razorpay&logoColor=white" alt="Razorpay" />
  <img src="https://img.shields.io/badge/UPI_Payments-097939?style=for-the-badge&logo=googlepay&logoColor=white" alt="UPI Payments" />
</p>

### 🧰 Development Tools

<p align="left">
  <img src="https://img.shields.io/badge/Visual_Studio_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white" alt="Visual Studio Code" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  <img src="https://img.shields.io/badge/npm-CB3837?style=for-the-badge&logo=npm&logoColor=white" alt="npm" />
</p>

### ⚙️ Technologies at a Glance

| Category                    | Technologies            |
| :-------------------------- | :---------------------- |
| 📱 **Mobile Framework**     | React Native            |
| 🚀 **Development Platform** | Expo                    |
| 💻 **Programming Language** | JavaScript              |
| 🔐 **Authentication**       | Firebase Authentication |
| ☁️ **Database**             | Cloud Firestore         |
| 💳 **Payment Gateway**      | Razorpay                |
| 💸 **Payment Method**       | UPI                     |
| 🔧 **Version Control**      | Git & GitHub            |
| 📦 **Package Manager**      | npm                     |


---

# 🏗️ System Architecture

```text
                    ┌─────────────────────────┐
                    │      Subam Farms        │
                    │    React Native App     │
                    └────────────┬────────────┘
                                 │
                ┌────────────────┴────────────────┐
                │                                 │
                ▼                                 ▼
       Authentication Layer              Application Modules
                │                                 │
                ▼                                 │
     Firebase Authentication                      │
                                                  │
                     ┌────────────────────────────┼─────────────────────────┐
                     │                            │                         │
                     ▼                            ▼                         ▼
              Product Module                Order Module              Cart Module
                     │                            │                         │
                     └────────────────────────────┼─────────────────────────┘
                                                  │
                                                  ▼
                                         Cloud Firestore
                                                  │
                                    ┌─────────────┴─────────────┐
                                    │                           │
                                    ▼                           ▼
                              User Data                    Order Data
                                    │                           │
                                    └─────────────┬─────────────┘
                                                  │
                                                  ▼
                                          Payment Module
                                                  │
                                                  ▼
                                            Razorpay API
```

---

# 📂 Project Structure

```text
subam-farms/
│
├── assets/
│   ├── images/
│   ├── icons/
│   └── fonts/
│
├── src/
│   │
│   ├── components/
│   │   ├── ProductCard.js
│   │   ├── CartItem.js
│   │   ├── CustomButton.js
│   │   └── LoadingIndicator.js
│   │
│   ├── screens/
│   │   ├── auth/
│   │   │   ├── LoginScreen.js
│   │   │   ├── SignupScreen.js
│   │   │   └── UserTypeScreen.js
│   │   │
│   │   ├── buyer/
│   │   │   ├── HomeScreen.js
│   │   │   ├── ProductScreen.js
│   │   │   ├── CartScreen.js
│   │   │   ├── CheckoutScreen.js
│   │   │   ├── OrdersScreen.js
│   │   │   └── ProfileScreen.js
│   │   │
│   │   └── seller/
│   │       ├── SellerDashboard.js
│   │       ├── AddProductScreen.js
│   │       ├── ManageProductsScreen.js
│   │       ├── SellerOrdersScreen.js
│   │       └── PaymentDetailsScreen.js
│   │
│   ├── navigation/
│   │   ├── AppNavigator.js
│   │   ├── AuthNavigator.js
│   │   ├── BuyerNavigator.js
│   │   └── SellerNavigator.js
│   │
│   ├── services/
│   │   ├── firebaseConfig.js
│   │   └── paymentService.js
│   │
│   ├── context/
│   │   ├── AuthContext.js
│   │   └── CartContext.js
│   │
│   ├── utils/
│   │   ├── constants.js
│   │   └── helpers.js
│   │
│   └── config/
│       └── config.js
│
├── App.js
├── app.json
├── package.json
├── .gitignore
└── README.md
```

> The actual project structure may vary depending on the implementation and development stage.

---

# 🔥 Firebase Integration

Subam Farms uses Firebase services for authentication and cloud-based data management.

## Firebase Authentication

Firebase Authentication manages:

* User registration.
* Secure login.
* Authentication state.
* Account management.
* Role-based application access.

## Cloud Firestore

Cloud Firestore stores and manages:

* User profiles.
* Buyer categories.
* Seller information.
* Product details.
* Product availability.
* Inventory information.
* Shopping cart data.
* Customer orders.
* Payment references.
* Order statuses.

---

# 🗃️ Suggested Firestore Database Structure

```text
users/
│
└── userId/
    ├── fullName
    ├── email
    ├── phoneNumber
    ├── role
    ├── buyerType
    ├── address
    ├── apartmentName
    ├── blockNumber
    └── doorNumber


products/
│
└── productId/
    ├── name
    ├── category
    ├── price
    ├── stock
    ├── imageUrl
    ├── isAvailable
    └── createdAt


orders/
│
└── orderId/
    ├── userId
    ├── products
    ├── totalAmount
    ├── paymentId
    ├── paymentStatus
    ├── orderStatus
    ├── deliveryAddress
    └── createdAt


notifications/
│
└── notificationId/
    ├── title
    ├── message
    ├── targetUsers
    └── createdAt
```

---

# 💳 Razorpay Payment Integration

Subam Farms integrates Razorpay to support digital payment workflows.

The payment process follows the workflow:

```text
Buyer Checkout
      │
      ▼
Calculate Order Amount
      │
      ▼
Initiate Razorpay Payment
      │
      ▼
Customer Completes Payment
      │
      ▼
Payment Result Received
      │
      ▼
Create / Update Order
      │
      ▼
Store Payment Reference
      │
      ▼
Display Order Confirmation
```

## 🔐 Payment Security

Sensitive payment credentials must never be stored directly inside the mobile application source code.

The following information should not be committed to a public GitHub repository:

* Razorpay Key Secret
* Firebase Admin credentials
* Service account JSON files
* Private API keys
* Environment variables containing secrets

> For production payment processing, payment order creation and signature verification should be performed through a secure backend service rather than trusting the mobile client alone.

---

# 🔒 Security

The application follows fundamental mobile application security practices:

* Firebase-based user authentication.
* Role-based user workflows.
* Protected access to user-specific information.
* Secure management of configuration values.
* Firestore Security Rules for database access control.
* Separation of buyer and seller functionality.
* Server-side payment verification for production deployments.
* Prevention of sensitive credential exposure through GitHub.

---

# ⚙️ Installation and Setup

## Prerequisites

Ensure the following software is installed:

* Node.js
* npm
* Git
* Expo Go or an Expo Development Build
* Android Studio for Android development
* A Firebase project
* A Razorpay developer account

---

## 1. Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
```

---

## 2. Navigate to the Project Directory

```bash
cd subam-farms
```

---

## 3. Install Dependencies

```bash
npm install
```

---

## 4. Configure Firebase

Create or update:

```text
src/services/firebaseConfig.js
```

Configure the Firebase project credentials according to the application's environment setup.

> Do not commit private server credentials or service account files.

---

## 5. Start the Application

```bash
npx expo start
```

To clear the Metro cache:

```bash
npx expo start -c
```

---

## 6. Run on Android

```bash
npx expo run:android
```

Alternatively, scan the development QR code using Expo Go when the project dependencies are compatible with the installed Expo Go SDK.

---

# 📱 Core Application Modules

| Module               | Description                                              |
| -------------------- | -------------------------------------------------------- |
| Authentication       | User signup, login, and authentication state management  |
| User Management      | Management of sellers and 3 buyer categories             |
| Product Management   | Add, update, and manage available products               |
| Inventory Management | Manage product availability and stock                    |
| Shopping Cart        | Add, remove, and update product quantities               |
| Checkout             | Review products, delivery information, and total amount  |
| Payment              | Razorpay-based digital payment processing                |
| Order Management     | Create, monitor, and update customer orders              |
| Notifications        | Communicate stock and product availability updates       |
| Seller Dashboard     | Centralized management of products, orders, and payments |

---

# 🎯 Project Objectives

The primary objectives of Subam Farms are to:

* Digitize local vegetable and grocery ordering.
* Connect sellers directly with different customer categories.
* Simplify product and inventory management.
* Provide customers with a convenient mobile shopping experience.
* Enable digital payments through Razorpay.
* Improve order organization through a daily cutoff workflow.
* Provide role-specific functionality.
* Build a scalable foundation for future business expansion.

---

# 🚀 Future Enhancements

The following features can be implemented in future releases:

* Real-time delivery tracking.
* Push notifications using Firebase Cloud Messaging.
* Advanced sales analytics.
* Seller revenue dashboards.
* Automated inventory alerts.
* Product recommendations.
* Customer order history analytics.
* Discount coupons and promotional campaigns.
* Multiple payment options.
* Multiple seller support.
* Product reviews and ratings.
* In-app customer support.
* Automated invoice generation.
* Multi-language support.
* Advanced search and filtering.
* Location-based delivery management.
* Play Store production deployment.

---

# 📊 Project Highlights

* Supports **2 primary application roles**.
* Provides customized workflows for **3 distinct buyer categories**.
* Implements **5+ core mobile commerce modules**.
* Integrates Firebase Authentication and Cloud Firestore.
* Supports digital payments through Razorpay.
* Implements an **8:00 PM daily order cutoff workflow**.
* Provides seller-side inventory, order, and payment management.
* Uses a modular React Native application architecture.

---

# 🧪 Development Status

🚧 **Currently Under Active Development**

Core application features, Firebase integration, buyer and seller workflows, payment processing, and production deployment capabilities are being developed and tested incrementally.

---

# 🤝 Contributing

Contributions, suggestions, and improvements are welcome.

To contribute:

1. Fork the repository.
2. Create a new feature branch.
3. Implement your changes.
4. Commit the changes.
5. Push the branch to your fork.
6. Submit a Pull Request.

---

# 📄 License

This project is intended for educational, portfolio, and business development purposes.

Add an appropriate open-source license before accepting external contributions or allowing third-party redistribution.

---

# 👨‍💻 Developer

**Akkinapalli Nirmal Kumar**

B.Tech Student | Mobile Application Developer | Full-Stack Developer

Developed as a real-world mobile commerce solution focused on simplifying local vegetable and grocery ordering, inventory management, digital payments, and customer order processing.

---

# ⭐ Support

If you find this project useful or interesting, consider giving the repository a ⭐ on GitHub.

---

<p align="center">
  <strong>Built with React Native, Expo, Firebase, and Razorpay</strong>
</p>

<p align="center">
  Connecting Local Sellers with Digital Customers 🌱
</p>
