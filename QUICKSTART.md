# ⚡ Quick Start - MongoDB Setup (5 Minutes)

## Step 1: Install MongoDB (2 minutes)

### Windows
1. Download: https://www.mongodb.com/try/download/community
2. Run installer `.msi` file
3. Click "Next" → "Next" → Install
4. Done! MongoDB starts automatically.

### Mac
```bash
brew tap mongodb/brew
brew install mongodb-community
brew services start mongodb-community
```

### Linux (Ubuntu)
```bash
sudo apt-get install -y mongodb
sudo systemctl start mongodb
```

---

## Step 2: Start Your App (30 seconds)

```bash
cd E:\Bolt-Collapse-1\Bolt-Collapse-1
npm run dev
```

**Expected output:**
```
✓ MongoDB connected: localhost:27017
✓ Server running at http://localhost:5001
```

---

## Step 3: Test It (2 minutes)

1. **Open browser:** `http://localhost:5001/signup`

2. **Create account:**
   - Username: `testuser`
   - Email: `test@example.com`
   - Password: `password123`
   - Click "Create Account"

3. **Create product:**
   - Click "Submit" in navbar
   - Fill: Title, Category, Description
   - Click "Submit"

4. **Verify persistence:**
   - Click product to view
   - Add upvote + comment
   - Logout (click user menu → Logout)
   - **Re-login** with your email/password
   - Your product and comments are still there! ✅

---

## That's It! 🎉

Your app now has:
- ✅ Real user accounts (stored in database)
- ✅ Products saved permanently
- ✅ Comments linked to users
- ✅ Secure password hashing
- ✅ JWT authentication tokens
- ✅ Data persists across restarts

---

## Alternative: Use MongoDB Atlas (Cloud)

If you don't want to install MongoDB locally:

1. **Create account:** https://www.mongodb.com/cloud/atlas (free)
2. **Create cluster:** Select M0 (free tier)
3. **Get connection string:** Copy from "Connect" button
4. **Update `.env`:**
   ```
   MONGODB_URI=mongodb+srv://your:password@cluster0.xxxxx.mongodb.net/launchhub?retryWrites=true&w=majority
   ```
5. **Restart:** `npm run dev`

---

## Troubleshooting

### ❌ "MongoDB connection refused"
**Solution:** Start MongoDB
- Windows: Already running (installed as service)
- Mac: `brew services start mongodb-community`
- Linux: `sudo systemctl start mongodb`

### ❌ "Server won't start"
**Solution:** Check error in terminal
- Missing MongoDB? Install it
- Wrong MongoDB URI? Check `.env`

### ❌ "Can't signup/login"
**Solution:** MongoDB must be running

---

## Test with Demo Account

Already have MongoDB running?

1. Go to `http://localhost:5001/login`
2. Email: `demo@example.com`
3. Password: `demo123`
4. Create new products!

---

## What's Stored in Database?

```
Users Collection
├─ username (unique)
├─ email (unique)
├─ password (bcrypted)
└─ avatar

Products Collection
├─ title, description
├─ category, logo
├─ upvotes, views
├─ createdBy (user ID)
└─ upvotedBy (array of user IDs)

Comments Collection
├─ text
├─ productId (which product)
└─ userId (who commented)

Notifications Collection
├─ userId (for who)
├─ type (upvote, comment, etc)
└─ message
```

---

## Next Steps

1. **For detailed setup:** Read [MONGODB_SETUP.md](MONGODB_SETUP.md)
2. **For architecture:** Read [SETUP_COMPLETE.md](SETUP_COMPLETE.md)
3. **For API testing:** See MONGODB_SETUP.md → Testing section

---

## Key Features Now Active

| Feature | Before | After |
|---------|--------|-------|
| User Accounts | Mock only | Real + Persistent |
| Products | Lost on restart | Saved forever |
| Comments | Mock data | Real + Linked |
| Passwords | Plain text | Hashed + Secure |
| Login Sessions | Every reload | 30-day tokens |
| Data | Disappears | Permanent |

---

**Questions?** Check [MONGODB_SETUP.md](MONGODB_SETUP.md) for detailed guides!

**Ready?** Start with: `npm run dev` 🚀
