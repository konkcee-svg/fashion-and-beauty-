# Fashion & Beauty E-commerce PWA

A premium, Amazon-inspired e-commerce platform focused on Fashion and Beauty, featuring an AI Stylist, Visual Search, and a Real-time Chat system.

## 🚀 Features

- **PWA Ready**: Installable on mobile and desktop for a native-like experience.
- **AI Stylist**: Personalized recommendations powered by Google Gemini.
- **Visual Search**: Scan products or upload images to find similar items.
- **Real-time Chat**: Direct communication between users and administrators.
- **Admin Dashboard**: Comprehensive management of products, orders, and users.
- **Modern UI**: Clean, responsive design built with Tailwind CSS.

## 📁 Project Structure

- `/client`: Next.js frontend (Customer Facing App)
- `/server`: Node.js & Express backend API
- `/admin`: Vite & React Admin Dashboard

## 🛠️ Tech Stack

- **Frontend**: Next.js 14, React, Tailwind CSS, Lucide Icons
- **Backend**: Node.js, Express, MongoDB, Socket.io
- **Admin**: Vite, React, Recharts (for analytics)
- **AI**: Google Gemini API
- **State Management**: React Context API

## 🏁 Getting Started

### 1. Prerequisites
- Node.js installed
- MongoDB installed and running (or a MongoDB Atlas URI)

### 2. Setup Backend
```bash
cd server
npm install
cp .env.example .env
# Edit .env with your MongoDB URI, JWT Secret, and Gemini API Key
npm run dev
```

### 3. Setup Client (PWA)
```bash
cd client
npm install
npm run dev
```
Visit `http://localhost:3000`

### 4. Setup Admin Dashboard
```bash
cd admin
npm install
npm run dev
```
Visit `http://localhost:3001` (Default admin email: `boomdingo28@gmail.com`)

## 🔐 Environment Variables (.env)

Ensure your `/server/.env` contains:
- `PORT`: 5000
- `MONGODB_URI`: Your MongoDB connection string
- `JWT_SECRET`: A secure random string for tokens
- `GEMINI_API_KEY`: Your Google AI Studio API key

## 💄 Customization

- **Logo & Branding**: Update `client/src/components/Header.tsx`
- **Product Categories**: Modify in `server/models/Product.js`
- **PWA Icons**: Replace icons in `client/public/icons/`

## 📄 License

This project is licensed under the MIT License.
