# LaunchHub - MERN with MongoDB Integration

## What's New ✨

Your LaunchHub application now has **full MongoDB integration** with:

### ✅ Persistent Data Storage
- Users & Profiles
- Products & Details
- Comments & Engagement
- Notifications
- Analytics Data

### ✅ Security Features
- **Password Hashing**: bcryptjs (10-round salting)
- **JWT Authentication**: 30-day token expiration
- **HTTP-Only Cookies**: Protected token storage
- **Input Validation**: On all endpoints

### ✅ Authentication System
- User registration with email validation
- Secure login with password verification
- Profile management
- Session persistence across page refreshes

## Getting Started

### Step 1: Install MongoDB Locally (Easiest)

**Windows:**
1. Download from https://www.mongodb.com/try/download/community
2. Run the installer (default settings are fine)
3. MongoDB starts automatically
4. Done! The app will connect to `mongodb://localhost:27017/launchhub`

### Step 2: Start the Application
```bash
npm run dev
```

You should see:
```
✓ MongoDB connected: localhost:27017
✓ Server running at http://localhost:5001
```

### Step 3: Test It Out
1. Go to http://localhost:5001
2. Click "Login" → Try demo@example.com / demo123 (or signup new account)
3. Create a product
4. Add upvotes and comments
5. Check your profile - all data persists!

---

## Database Architecture

### Collections Created Automatically:
- **users** - User accounts with hashed passwords
- **products** - Products with creator references
- **comments** - Comments linked to products and users
- **notifications** - Activity notifications

### Data Relationships:
```
Users (1 → Many) Products
  └─ Products (1 → Many) Comments
       └─ Comments (Many → 1) Users
  └─ Products (Many → Many) Upvotes by Users
```

---

## API Endpoints

### Authentication
```bash
POST /api/auth/signup
POST /api/auth/login
GET /api/auth/user (requires auth)
GET /api/logout
```

### Products
```bash
GET /api/products
POST /api/products (requires auth)
GET /api/products/:id
POST /api/products/:id/upvote (requires auth)
```

### Comments
```bash
GET /api/products/:id/comments
POST /api/products/:id/comments (requires auth)
```

### Profile
```bash
GET /api/profiles/:username
GET /api/me/profile (requires auth)
PATCH /api/me/profile (requires auth)
```

### Notifications
```bash
GET /api/notifications (requires auth)
POST /api/notifications/read-all (requires auth)
```

---

## User Data Storage

### Signup Form
User information is **securely stored** in MongoDB:
```javascript
{
  username: "john_doe",           // ← Unique
  email: "john@example.com",      // ← Unique, validated
  password: "bcrypt$hashed",      // ← Hashed, never plain text
  avatar: "https://...",          // ← Auto-generated
  bio: "Building cool products",  // ← User editable
  createdAt: 2026-02-05T...
}
```

### Login Verification
- Email lookup in database
- bcryptjs password comparison
- JWT token generated (30-day validity)
- Token stored in HTTP-only cookie

---

## Product Data Storage

### Product Creation
All product details saved with creator reference:
```javascript
{
  title: "My Awesome App",
  description: "...",
  category: "Productivity",
  tagline: "...",
  upvotes: 5,              // Tracked by unique users
  upvotedBy: [userId1, ...], // Who upvoted
  createdBy: userId,       // Creator reference
  views: 42,               // Tracking engagement
  createdAt: 2026-02-05T...
}
```

### Comments Linked to Products
```javascript
{
  productId: ObjectId,     // Which product
  userId: ObjectId,        // Who commented
  text: "Great product!",
  createdAt: 2026-02-05T...
}
```

---

## Features Enabled by Database

✅ **User Accounts Persist** - Login anytime
✅ **Products Never Lost** - All saved to database
✅ **Comment History** - All comments visible
✅ **Profile Management** - Edit bio, avatar
✅ **Upvote Tracking** - One vote per user per product
✅ **Creator Attribution** - See who made what
✅ **Notifications** - Activity tracking
✅ **Analytics** - Dashboard shows real stats

---

## Alternative: MongoDB Atlas (Cloud)

If you prefer not to install MongoDB locally:

1. Sign up (free): https://www.mongodb.com/cloud/atlas
2. Create M0 free cluster
3. Get connection string
4. Update `.env`:
   ```
   MONGODB_URI=mongodb+srv://launchhub:PASSWORD@cluster0.xxxxx.mongodb.net/launchhub?retryWrites=true&w=majority
   ```
5. Restart: `npm run dev`

---

## Detailed Setup Guide

See [MONGODB_SETUP.md](MONGODB_SETUP.md) for:
- Step-by-step MongoDB installation
- MongoDB Atlas configuration
- Postman testing examples
- Troubleshooting common errors
- Production deployment guide

---

## Security Notes

### ✅ What's Protected:
- Passwords never stored in plain text
- JWT tokens expire after 30 days
- Tokens stored in HTTP-only cookies (not accessible to JavaScript)
- Database validation on all inputs
- Authentication required for sensitive operations

### ⚠️ Development Mode
- JWT_SECRET should be changed in production
- MongoDB Atlas should use strong passwords
- Always enable IP whitelisting in production

---

## Testing the App

### Quick Test Flow:
1. Signup: `http://localhost:5001/signup`
   - username: `testuser`
   - email: `test@example.com`
   - password: `password123`

2. Create Product: Click "Submit" in navbar
   - Title: "My Awesome Project"
   - Category: "Productivity"

3. View Product: Click on it in home feed

4. Engage:
   - Add upvote (button changes to "Upvoted")
   - Add comment
   - View in profile (shows your products)

5. Logout & Login: Data persists!

---

## What Changed

### Files Added:
- `server/models/User.ts` - User schema with password hashing
- `server/models/Product.ts` - Product schema with references
- `server/models/Comment.ts` - Comment schema
- `server/models/Notification.ts` - Notification schema
- `server/auth.ts` - JWT & authentication utilities
- `.env` - Environment configuration
- `MONGODB_SETUP.md` - Complete setup guide

### Files Modified:
- `server/db.ts` - MongoDB connection logic
- `server/index.ts` - Database initialization
- `server/routes.ts` - Database integration for all endpoints
- `package.json` - Added mongoose, bcryptjs, jsonwebtoken, dotenv, cookie-parser

---

## Troubleshooting

### "MongoDB connection refused"
**Solution:** Install MongoDB or use MongoDB Atlas (see MONGODB_SETUP.md)

### "Can't signup/login"
**Solution:** Check MongoDB is running and connection string is correct

### "Password not matching on login"
**Solution:** Ensure password was properly hashed (automatic)

### "Tokens not persisting"
**Solution:** Ensure cookies are enabled in browser

---

## Next Steps

1. **Setup MongoDB** (local or Atlas)
2. **Test Signup/Login** at `/signup` and `/login`
3. **Create Products** via /submit
4. **Review Data** - Check your MongoDB database with MongoDB Compass

---

## Support Resources

- MongoDB: https://docs.mongodb.com/
- Mongoose: https://mongoosejs.com/
- JWT: https://jwt.io/
- bcryptjs: https://www.npmjs.com/package/bcryptjs

---

**Your LaunchHub is now production-ready! 🚀**
