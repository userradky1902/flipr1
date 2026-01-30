# Portfolio Full-Stack Application

A complete full-stack web application built with React, Node.js, Express, and MongoDB. This application includes a public-facing landing page and an admin panel for content management.

## 🚀 Features

### Landing Page
- **Hero Section** - Eye-catching introduction with call-to-action
- **Our Projects** - Dynamic project showcase fetched from database
- **Happy Clients** - Client testimonials with photos and reviews
- **Contact Form** - Fully functional contact form with backend integration
- **Newsletter Subscription** - Email subscription system

### Admin Panel
- **Project Management** - Add, view, and delete projects with image upload
- **Client Management** - Add, view, and delete client testimonials
- **Contact Submissions** - View all contact form submissions
- **Newsletter Subscribers** - View all newsletter subscriptions
- **Image Cropping** - Automatic image processing to 450x350 ratio

## 🛠️ Tech Stack

### Frontend
- React 18
- React Router DOM
- Axios
- CSS3

### Backend
- Node.js
- Express.js
- MongoDB with Mongoose
- Multer (file uploads)
- Sharp (image processing)
- CORS

## 📦 Installation

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or MongoDB Atlas)
- npm or yarn

### Clone the Repository
```bash
git clone <your-repo-url>
cd flipr-fullstack-app
```

### Backend Setup
```bash
cd backend
npm install
cp .env.example .env
# Edit .env file with your MongoDB connection string
npm start
```

The backend server will start on `http://localhost:5000`

### Frontend Setup
```bash
cd frontend
npm install
npm start
```

The frontend will start on `http://localhost:3000`

## 🔧 Environment Variables

### Backend (.env)
```
PORT=5000
MONGODB_URI=mongodb://localhost:27017/portfolio_db
# Or for MongoDB Atlas:
# MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/portfolio_db
```

### Frontend (Optional)
Create `.env` in frontend folder:
```
REACT_APP_API_URL=http://localhost:5000/api
```

## 📁 Project Structure

```
flipr-fullstack-app/
├── backend/
│   ├── config/
│   │   └── multer.js          # Image upload configuration
│   ├── models/
│   │   ├── Project.js         # Project schema
│   │   ├── Client.js          # Client schema
│   │   ├── Contact.js         # Contact schema
│   │   └── Newsletter.js      # Newsletter schema
│   ├── routes/
│   │   ├── projects.js        # Project routes
│   │   ├── clients.js         # Client routes
│   │   ├── contacts.js        # Contact routes
│   │   └── newsletter.js      # Newsletter routes
│   ├── uploads/               # Uploaded images
│   ├── server.js              # Main server file
│   └── package.json
│
└── frontend/
    ├── public/
    │   └── index.html
    ├── src/
    │   ├── assets/            # SVG icons and images
    │   ├── components/
    │   │   ├── Navbar.js
    │   │   ├── Hero.js
    │   │   ├── Projects.js
    │   │   ├── Clients.js
    │   │   ├── ContactForm.js
    │   │   └── Newsletter.js
    │   ├── pages/
    │   │   ├── LandingPage.js
    │   │   └── AdminDashboard.js
    │   ├── services/
    │   │   └── api.js         # API service layer
    │   ├── App.js
    │   └── index.js
    └── package.json
```

## 🌐 API Endpoints

### Projects
- `GET /api/projects` - Get all projects
- `POST /api/projects` - Create new project (with image)
- `PUT /api/projects/:id` - Update project
- `DELETE /api/projects/:id` - Delete project

### Clients
- `GET /api/clients` - Get all clients
- `POST /api/clients` - Create new client (with image)
- `PUT /api/clients/:id` - Update client
- `DELETE /api/clients/:id` - Delete client

### Contacts
- `GET /api/contacts` - Get all contact submissions
- `POST /api/contacts` - Submit contact form
- `DELETE /api/contacts/:id` - Delete contact

### Newsletter
- `GET /api/newsletter` - Get all subscriptions
- `POST /api/newsletter` - Subscribe to newsletter
- `DELETE /api/newsletter/:id` - Delete subscription

## 🚀 Deployment

### Backend Deployment (Heroku/Railway/Render)
1. Create account on deployment platform
2. Connect your GitHub repository
3. Set environment variables (MONGODB_URI, PORT)
4. Deploy

### Frontend Deployment (Vercel/Netlify)
1. Create account on deployment platform
2. Connect your GitHub repository
3. Set build command: `npm run build`
4. Set publish directory: `build`
5. Add environment variable: `REACT_APP_API_URL=<your-backend-url>`
6. Deploy

### MongoDB Atlas (Free Tier)
1. Create account at mongodb.com/cloud/atlas
2. Create a cluster
3. Add database user
4. Whitelist IP addresses (0.0.0.0/0 for all)
5. Get connection string and add to .env

## 📝 Usage

### Landing Page
1. Navigate to `http://localhost:3000`
2. View projects and client testimonials
3. Fill out contact form
4. Subscribe to newsletter

### Admin Panel
1. Navigate to `http://localhost:3000/admin`
2. Add new projects with images
3. Add new clients with testimonials
4. View contact form submissions
5. View newsletter subscribers

## ✨ Key Features Implemented

✅ Full CRUD operations for projects and clients  
✅ Image upload with automatic cropping (450x350)  
✅ Contact form with backend storage  
✅ Newsletter subscription system  
✅ Responsive design  
✅ Error handling  
✅ Loading states  
✅ Success/error messages  
✅ RESTful API architecture  
✅ Clean, modular code structure  

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is licensed under the MIT License.

## 👨‍💻 Author

Created for Flipr Placement Drive 2026

## 🙏 Acknowledgments

- React Documentation
- Express.js Documentation
- MongoDB Documentation
- Flipr Team
