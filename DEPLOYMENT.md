# Deployment Guide

## Frontend Deployment (Vercel/Netlify)

### Vercel
1. Install Vercel CLI: `npm i -g vercel`
2. Navigate to frontend: `cd frontend`
3. Run: `vercel`
4. Follow prompts
5. Add environment variable in Vercel dashboard:
   - `REACT_APP_API_URL` = your backend URL

### Netlify
1. Install Netlify CLI: `npm i -g netlify-cli`
2. Build frontend: `npm run build`
3. Run: `netlify deploy`
4. Deploy build directory
5. Add environment variables in Netlify dashboard

## Backend Deployment

### Heroku
```bash
cd backend
heroku create your-app-name
heroku config:set MONGODB_URI=your_mongodb_uri
heroku config:set PORT=5000
git push heroku main
```

### Railway
1. Sign up at railway.app
2. New Project → Deploy from GitHub
3. Select backend folder
4. Add environment variables:
   - `MONGODB_URI`
   - `PORT`
5. Deploy

### Render
1. Sign up at render.com
2. New Web Service
3. Connect GitHub repository
4. Build Command: `npm install`
5. Start Command: `npm start`
6. Add environment variables
7. Deploy

## Database Setup (MongoDB Atlas)

1. Go to mongodb.com/cloud/atlas
2. Create free cluster
3. Database Access → Add User
4. Network Access → Add IP (0.0.0.0/0 for testing)
5. Connect → Get connection string
6. Replace `<password>` in connection string
7. Add to backend .env:
   ```
   MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/portfolio_db?retryWrites=true&w=majority
   ```

## Post-Deployment

1. Update frontend API URL to point to deployed backend
2. Test all features:
   - Landing page loads
   - Projects display
   - Clients display
   - Contact form works
   - Newsletter subscription works
   - Admin panel functions
3. Add custom domain (optional)

## Important Notes

- Always use HTTPS in production
- Set proper CORS origins in backend
- Use environment variables for sensitive data
- Enable MongoDB IP whitelist properly
- Monitor application logs
- Set up error tracking (optional)

## Troubleshooting

### CORS Issues
Update backend server.js:
```javascript
app.use(cors({
  origin: 'https://your-frontend-url.com'
}));
```

### Database Connection
- Verify connection string
- Check IP whitelist
- Ensure database user has proper permissions

### Image Upload Issues
- Check file size limits
- Verify Sharp installation
- Ensure uploads directory exists and has write permissions
