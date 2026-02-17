#  Real-Time Chat Application — MERN Stack

A full-stack real-time chat platform designed to deliver seamless communication with secure authentication, live messaging, and responsive UI. Built using modern web technologies with a focus on performance, scalability, and user experience.



##  Overview

This application enables users to register, log in securely, and communicate instantly through real-time messaging. It demonstrates full-stack architecture, WebSocket integration, and robust state management.

##  Key Features

- Modern full-stack architecture using MERN
- Secure authentication and authorization with JWT
- Real-time messaging powered by Socket.io
- Live online/offline user presence
- Fast and responsive UI with TailwindCSS + DaisyUI
- Efficient global state management using Zustand
- Comprehensive error handling (client + server)
- Production-ready build and deployment setup
- Scalable backend design

## Tech Stack

**Frontend**
- React
- TailwindCSS
- Daisy UI
- Zustand

**Backend**
- Node.js
- Express.js
- MongoDB
- Socket.io
- JWT Authentication

## ⚙️ Environment Variables

Create a `.env` file in the root directory:

```env
PORT=your_port
MONGO_DB_URI=your_mongodb_connection
JWT_SECRET=your_secret_key
NODE_ENV=development
