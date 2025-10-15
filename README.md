# ⚡ TypeScript + Node.js + Express + MongoDB Boilerplate  

🚀 A production-ready **backend starter template** built with **TypeScript**, **Node.js**, **Express**, and **MongoDB** — designed to help you **kickstart your backend project** quickly and efficiently.  

Whether you’re building a small web app or an enterprise-scale API, this boilerplate provides a clean, scalable, and secure foundation with best practices baked in.  

---

## 🧩 Tech Stack

- **TypeScript** – Strongly typed JavaScript for scalable, maintainable applications  
- **Node.js** – Asynchronous, event-driven runtime for fast and lightweight apps  
- **Express.js** – Minimal web framework for building RESTful APIs  
- **MongoDB** – Flexible NoSQL database for modern applications  

---

## ✨ Features

This boilerplate comes packed with everything you need to get started:

### 🏗️ Organized Project Structure
A clean and modular codebase designed for scalability and clarity:
```
models/ | controllers/ | routes/ | configs/ | utils/ | middlewares/ | services/ | errors/ | interfaces/ | secrets/
```

### 🧱 Centralized Error Handling
Global error management ensures consistent and safe API responses across the application.

### 📜 Centralized Logging (via Winston)
Integrated **Winston logger** to track errors, info, and debug logs in a structured way.

### 👤 User CRUD APIs
Pre-built **Create**, **Read**, **Update**, and **Delete** endpoints for user management — a quick start for any project.

### 🔐 Secure Authentication System
Implements **Access Tokens** and **Refresh Tokens** using JWT for robust and secure user authentication.

### ✅ Data Validation with Zod
Leverages **Zod** for input validation to ensure reliable and predictable API behavior.

### 🧩 MongoDB ORM Setup
Uses **Mongoose ORM** for seamless MongoDB integration with example models and schemas.

---

## 🚀 Getting Started

### 📦 Installation
Clone this repository and install dependencies:
```bash
git clone https://github.com/your-username/ts-node-express-mongo-boilerplate.git
cd ts-node-express-mongo-boilerplate
npm install
```

### ⚙️ Environment Setup
Create a `.env` file in the root directory and add your environment variables:
```bash
PORT=5000
MONGO_URI=
# JWT
ACCESS_TOKEN_EXPIRES_IN="900"
REFRESH_TOKEN_EXPIRES_IN="2592000"

# For HS256:
JWT_ACCESS_SECRET=
JWT_REFRESH_SECRET=

# If you prefer RS256, instead store path or values for keys (recommended for production)
JWT_PRIVATE_KEY_PATH="./src/secrets/jwt_private_key.pem"
JWT_PUBLIC_KEY_PATH="./src/secrets/jwt_public_key.pem"

COOKIE_DOMAIN=localhost
NODE_ENV=development
```

### ▶️ Run the Project
**Development Mode**
```bash
npm run dev
```

**Production Build**
```bash
npm run build
npm start
```

---

## 📁 Folder Structure

Here’s the project structure you’ll get:

```
📦 src/
 ┣ 📂 config/          # Environment configurations and app setup
 ┣ 📂 controllers/     # Route controllers (business logic)
 ┣ 📂 errors/          # Custom error classes and global error handling
 ┣ 📂 interfaces/      # TypeScript interfaces and type definitions
 ┣ 📂 middlewares/     # Express middlewares (auth, validation, etc.)
 ┣ 📂 models/          # MongoDB models (Mongoose)
 ┣ 📂 routes/          # API route definitions
 ┣ 📂 secrets/         # Token utilities or secret management
 ┣ 📂 services/        # Service layer (database and business logic)
 ┣ 📂 utils/           # Helper and utility functions
 ┗ 📜 index.ts         # Main server entry point

📜 .gitignore          # Files and folders ignored by git
📜 package.json        # Project dependencies and scripts
📜 README.md           # Project documentation
📜 tsconfig.json       # TypeScript configuration
```

---

## 🧠 Why Use This Boilerplate?

✅ **Faster Setup** – Skip repetitive setup tasks and start coding right away  
✅ **Scalable Architecture** – Follows industry best practices for long-term projects  
✅ **Secure by Default** – JWT-based authentication and proper error handling  
✅ **Type-Safe** – Full TypeScript support with type definitions  
✅ **Developer-Friendly** – Logging, validation, and modular folder organization  

---

## 🏁 Ready to Build?

Clone the repo, customize it, and start building! 💪  

If this project saves you time, please consider **🌟 starring the repository** — it helps others discover it too.  


### 👨‍💻 Author
**Your Name**  
📧 [pranshu.duneja021@gmail.com]   
