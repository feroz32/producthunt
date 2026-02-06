# MongoDB Setup Guide for LaunchHub

## Overview
LaunchHub now supports MongoDB for persistent data storage. Users, products, comments, and notifications are all stored in the database.

## Quick Start Options

### Option 1: Local MongoDB (Recommended for Development)

#### Windows Installation:
1. Download MongoDB Community Server from https://www.mongodb.com/try/download/community
2. Run the installer and follow the setup wizard
3. MongoDB will be installed as a Windows Service and runs automatically
4. Verify installation by opening PowerShell and running:
   ```powershell
   mongosh
   ```
   You should see a MongoDB shell prompt.

#### Verify .env Configuration:
Make sure your `.env` file contains:
```
MONGODB_URI=mongodb://localhost:27017/launchhub
NODE_ENV=development
JWT_SECRET=your_super_secret_jwt_key_change_this_in_production_12345
```

#### Start the Application:
```bash
npm run dev
```

---

### Option 2: MongoDB Atlas Cloud (Recommended for Production)

1. **Create Free Account:**
   - Go to https://www.mongodb.com/cloud/atlas
   - Click "Start free"
   - Sign up with email/Google/GitHub

2. **Create a Cluster:**
   - Click "Create Deployment"
   - Select "M0 FREE" (always free tier)
   - Choose your region
   - Click "Create Deployment"

3. **Set Up Authentication:**
   - Username: `launchhub`
   - Password: Create a strong password
   - Click "Create User"

4. **Whitelist IP Address:**
   - Click "Add IP Address"
   - Select "Allow Access from Anywhere" (for development)
   - Confirm

5. **Get Connection String:**
   - Click "Drivers" or "Connect"
   - Copy the connection string
   - Replace `<password>` with your password
   - Replace `myFirstDatabase` with `launchhub`
   - Example: `mongodb+srv://launchhub:PASSWORD@cluster0.xxxxx.mongodb.net/launchhub?retryWrites=true&w=majority`

6. **Update .env File:**
   ```
   MONGODB_URI=mongodb+srv://launchhub:YOUR_PASSWORD@cluster0.xxxxx.mongodb.net/launchhub?retryWrites=true&w=majority
   NODE_ENV=development
   JWT_SECRET=your_super_secret_jwt_key_change_this_in_production_12345
   ```

7. **Restart Server:**
   ```bash
   npm run dev
   ```
   You should see: `✓ MongoDB connected: cluster0.xxxxx.mongodb.net`

---

## Database Schema

### Users Collection
```javascript
{
  _id: ObjectId,
  username: String,        // Unique, min 3 chars
  email: String,           // Unique, email format
  password: String,        // Hashed with bcryptjs
  bio: String,            // Optional
  avatar: String,         // URL, auto-generated
  createdAt: Date
}
```

### Products Collection
```javascript
{
  _id: ObjectId,
  title: String,
  description: String,
  tagline: String,
  category: String,
  logo: String,           // Image URL
  upvotes: Number,
  views: Number,
  badge: String,          // "trending", "new", "top"
  createdBy: ObjectId,    // Reference to User
  upvotedBy: [ObjectId],  // Array of User IDs
  createdAt: Date
}
```

### Comments Collection
```javascript
{
  _id: ObjectId,
  productId: ObjectId,    // Reference to Product
  userId: ObjectId,       // Reference to User
  text: String,
  createdAt: Date
}
```

### Notifications Collection
```javascript
{
  _id: ObjectId,
  userId: ObjectId,       // Reference to User
  type: String,          // "upvote", "comment", "new_product"
  message: String,
  productId: ObjectId,   // Optional
  relatedUserId: ObjectId, // Optional
  isRead: Boolean,
  createdAt: Date
}
```

---

## Authentication

### Password Security
- Passwords are hashed using **bcryptjs** before storage
- 10-round salt generation for each password
- Never stored in plain text

### JWT Tokens
- 30-day expiration
- Stored in HTTP-only cookies
- Used for all authenticated endpoints

### API Endpoints

#### Auth
- `POST /api/auth/signup` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/user` - Get current user (requires auth)
- `GET /api/logout` - Logout user

#### Products
- `GET /api/products` - List all products
- `GET /api/products/:id` - Get single product
- `POST /api/products` - Create product (requires auth)
- `POST /api/products/:id/upvote` - Upvote product (requires auth)
- `GET /api/products/:id/comments` - Get comments
- `POST /api/products/:id/comments` - Add comment (requires auth)

#### Profile
- `GET /api/profiles/:username` - Get user profile
- `GET /api/me/profile` - Get own profile (requires auth)
- `PATCH /api/me/profile` - Update profile (requires auth)

#### Notifications
- `GET /api/notifications` - Get notifications (requires auth)
- `POST /api/notifications/read-all` - Mark all as read (requires auth)

#### Analytics
- `GET /api/analytics/dashboard` - Get analytics (requires auth)

---

## Testing the Setup

### Using Postman or Thunder Client

1. **Sign Up:**
   ```
   POST http://localhost:5001/api/auth/signup
   Body (JSON):
   {
     "username": "testuser",
     "email": "test@example.com",
     "password": "password123"
   }
   ```

2. **Login:**
   ```
   POST http://localhost:5001/api/auth/login
   Body (JSON):
   {
     "email": "test@example.com",
     "password": "password123"
   }
   ```

3. **Create Product:**
   ```
   POST http://localhost:5001/api/products
   Headers: (Cookie from login will be sent automatically)
   Body (JSON):
   {
     "title": "My Awesome App",
     "description": "An amazing product",
     "category": "Productivity",
     "tagline": "Work smarter"
   }
   ```

4. **Upvote Product:**
   ```
   POST http://localhost:5001/api/products/PRODUCT_ID/upvote
   (Auth required - uses token from login)
   ```

5. **Add Comment:**
   ```
   POST http://localhost:5001/api/products/PRODUCT_ID/comments
   Body (JSON):
   {
     "text": "This is amazing!"
   }
   ```

---

## Troubleshooting

### MongoDB Connection Errors

**Error: `ECONNREFUSED`**
- Local MongoDB is not running
- Solution: Start MongoDB Service on Windows

**Error: `ENOTFOUND`**
- MongoDB Atlas DNS cannot be resolved
- Solution: Check internet connection and MongoDB URI in .env

**Error: `authentication failed`**
- Wrong password in connection string
- Solution: Verify password and escape special characters with URL encoding

### Server Won't Start

1. Check `npm run dev` output for specific errors
2. Ensure `.env` file exists in root directory
3. Verify Node.js version: `node --version` (should be 18+)
4. Clear node_modules: `npm install`

---

## Data Persistence

### Before This Update
- All data was mock/in-memory
- Data was lost on server restart
- No user accounts actually created

### After MongoDB Integration
- ✅ All user accounts saved permanently
- ✅ Products saved with creator information
- ✅ Comments linked to users
- ✅ Authentication tokens work across sessions
- ✅ User profiles persist
- ✅ Upvotes are tracked per user

---

## Production Deployment

For production, update your `.env` with:
1. MongoDB Atlas connection string with strong password
2. Strong JWT_SECRET (use a random 32+ char string)
3. Set NODE_ENV=production

Example production .env:
```
MONGODB_URI=mongodb+srv://launchhub:STRONG_PASSWORD@cluster0.xxxxx.mongodb.net/launchhub?retryWrites=true&w=majority
JWT_SECRET=asdfjkl;asdfjkl;asdfjkl;asdfjkl;asdfjkl;asdfjkl;
NODE_ENV=production
PORT=5001
```

---

## Support

For MongoDB issues:
- MongoDB Docs: https://docs.mongodb.com/
- MongoDB Atlas Setup: https://docs.mongodb.com/atlas/getting-started/
- Mongoose Docs: https://mongoosejs.com/

For authentication issues:
- JWT: https://jwt.io/
- bcryptjs: https://github.com/dcodeIO/bcrypt.js
