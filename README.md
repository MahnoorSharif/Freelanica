# Freelanica

A full-stack freelancing platform built with the MERN stack (MongoDB, Express.js, React, Node.js) — connecting clients with freelancers for services, orders, and real-time chat.

## 🚀 Features

- User authentication (JWT-based)
- Service listings and orders management
- Real-time chat between users
- User dashboard with profile management
- Testimonials section
- Image upload support (profile pictures, service images, chat files)

## 🛠️ Tech Stack

- **Backend:** Node.js, Express.js
- **Database:** MongoDB (Mongoose)
- **Authentication:** JWT (JSON Web Tokens)
- **File Uploads:** Multer

## 📸 Screenshots

### Workflow
![Workflow](./screenshots/workflow.png)

### Welcome Screen
![Welcome Screen](./screenshots/Welcome_Screen.png)

### Dashboard
![Dashboard](./screenshots/Dashboard.png)

### Profile Overview
![Profile Overview](./screenshots/Profile_Overview.png)

### Services
![Services](./screenshots/Services.png)

## ⚙️ Installation & Setup

1. Clone the repository

   ```
   git clone https://github.com/YOUR-USERNAME/freelanica.git
   cd freelanica
   ```

2. Install dependencies

   ```
   npm install
   ```

3. Create a `.env` file in the root directory and add the following variables:

   ```
   PORT=1900
   MONGO_URI=your_mongodb_connection_string
   JWT_SECRET=your_jwt_secret
   ```

4. Run the server

   ```
   node server.js
   ```

## 📂 Project Structure

```
freelanica/
├── config/          # Database configuration
├── controllers/     # Route controllers
├── middleware/      # Auth & upload middleware
├── models/          # Mongoose models
├── routes/          # API routes
├── uploads/         # Uploaded files (profile pics, service images, chats)
├── screenshots/     # Project screenshots
└── server.js        # Entry point
```

## 👩‍💻 Author

**Mahnoor Sharif**