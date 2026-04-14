# 🌱 Farmify – Farm Fresh Produce Marketplace  

**Farmify** is a full-stack MERN application designed to connect farmers directly with consumers, enabling seamless access to fresh, organic produce while simplifying the buying and selling process.

---

## 🚀 Live Demo  

- **Frontend:** https://farmify-delta.vercel.app/  
- **Backend API:** https://farmify-6dut.onrender.com  

---

## ✨ Key Features  

### 👥 User Functionality  
- 🔐 **Authentication & Authorization** – Secure login using JWT  
- 🛒 **Product Browsing** – Explore farm-fresh produce  
- 📦 **Order Placement** – Select products and manage quantities  
- 📍 **Address Management** – Add delivery details  
- 💳 **Secure Payments** – Reliable payment integration  
- 📊 **Order History** – Track previous orders  

### 👨‍💼 Admin Functionality  
- 👥 **User Management** – Manage registered users  
- 🛍 **Product Management** – Add, update, delete products  
- 📦 **Order Management** – Track and update orders  
- 💰 **Payment Tracking** – Monitor transactions  
- 🖼 **Image Management** – Upload product images  

---

## 🛠️ Tech Stack  

- **Frontend:** React.js, CSS3, React Router, Axios  
- **Backend:** Node.js, Express.js  
- **Database:** MongoDB Atlas, Mongoose  
- **Authentication:** JWT, bcrypt  
- **File Upload:** Multer  
- **Deployment:** Vercel (Frontend), Render (Backend)  

---

## 📦 Installation & Setup  

```bash
# Clone the repository
git clone https://github.com/arunsamy4444/Farmify.git

# Install frontend dependencies
cd client
npm install

# Install backend dependencies
cd ../server
npm install

## 🔧 Environment Variables  

### Frontend (.env)
```env
REACT_APP_BASE_URL=your_backend_url
### Backend (.env)
MONGO_URI=your_mongodb_uri
JWT_SECRET=your_jwt_secret
PORT=5000

