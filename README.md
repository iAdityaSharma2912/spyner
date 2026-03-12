# 👁 SPYner — Theories. Ideas. Truth.

A full-stack social platform for conspiracy theorists, truth seekers, and curious minds. Built with React, Node.js, MongoDB, and Cloudinary.

---

## 📁 Project Structure

```
spyner/
├── backend/
│   ├── config/
│   │   ├── db.js              # MongoDB connection
│   │   └── cloudinary.js      # Cloudinary + multer setup
│   ├── controllers/
│   │   ├── authController.js  # Register, login, profile
│   │   ├── postController.js  # CRUD, voting, trending
│   │   ├── commentController.js
│   │   ├── communityController.js
│   │   ├── creditController.js
│   │   └── userController.js
│   ├── middleware/
│   │   └── auth.js            # JWT middleware
│   ├── models/
│   │   ├── User.js
│   │   ├── Post.js
│   │   ├── Comment.js
│   │   ├── Community.js
│   │   ├── Transaction.js
│   │   └── Notification.js
│   ├── routes/
│   │   ├── auth.js
│   │   ├── posts.js
│   │   ├── comments.js
│   │   ├── communities.js
│   │   ├── credits.js
│   │   ├── users.js
│   │   └── notifications.js
│   ├── server.js
│   ├── package.json
│   └── .env.example
└── frontend/
    ├── src/
    │   ├── components/
    │   │   ├── layout/Layout.jsx       # Navbar + layout
    │   │   ├── post/PostCard.jsx       # Post card with voting
    │   │   ├── post/CreatePost.jsx     # Post creation modal
    │   │   ├── comments/CommentSection.jsx  # Nested comments
    │   │   ├── common/SearchBar.jsx
    │   │   └── common/NotificationDropdown.jsx
    │   ├── context/AuthContext.jsx     # Auth state
    │   ├── pages/
    │   │   ├── Dashboard.jsx           # Main feed
    │   │   ├── TrendingPage.jsx
    │   │   ├── CommunityPage.jsx
    │   │   ├── CommunityDetail.jsx
    │   │   ├── CreditsPage.jsx         # Buy/send/leaderboard
    │   │   ├── ProfilePage.jsx
    │   │   ├── PostDetail.jsx
    │   │   ├── LoginPage.jsx
    │   │   ├── RegisterPage.jsx
    │   │   └── NotFound.jsx
    │   ├── services/api.js             # Axios instance
    │   ├── App.jsx
    │   └── main.jsx
    ├── index.html
    ├── vite.config.js
    ├── tailwind.config.js
    └── package.json
```

---

## 🚀 Step-by-Step Setup Guide

### Prerequisites

Before starting, make sure you have installed:
- **Node.js** v18+ → https://nodejs.org
- **npm** v9+ (comes with Node)
- A **MongoDB Atlas** account (free) → https://mongodb.com/atlas
- A **Cloudinary** account (free) → https://cloudinary.com

---

### Step 1: Clone / Download the Project

```bash
# If downloaded as ZIP, extract it, then:
cd spyner
```

---

### Step 2: Set Up MongoDB Atlas

1. Go to https://mongodb.com/atlas and create a free account
2. Create a new **Cluster** (free tier is fine)
3. Click **"Connect"** → **"Connect your application"**
4. Copy the connection string: `mongodb+srv://user:pass@cluster.mongodb.net/spyner`
5. Replace `<password>` with your actual DB password

---

### Step 3: Set Up Cloudinary

1. Go to https://cloudinary.com and sign up (free)
2. From the Dashboard, copy:
   - **Cloud Name**
   - **API Key**
   - **API Secret**

---

### Step 4: Configure Backend Environment

```bash
cd backend
cp .env.example .env
```

Edit `.env` with your actual values:

```env
PORT=5000
MONGO_URI=mongodb+srv://youruser:yourpass@cluster.mongodb.net/spyner
JWT_SECRET=make-this-a-long-random-string-like-abc123xyz456
JWT_EXPIRE=7d
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
CLIENT_URL=http://localhost:5173
NODE_ENV=development
```

**Generate a secure JWT secret:**
```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

---

### Step 5: Install Backend Dependencies

```bash
cd backend
npm install
```

---

### Step 6: Start the Backend Server

```bash
# Development (auto-restart on changes):
npm run dev

# Production:
npm start
```

You should see:
```
🚀 SPYner server running on port 5000
✅ MongoDB connected: cluster.mongodb.net
```

---

### Step 7: Install Frontend Dependencies

Open a **new terminal window**:

```bash
cd frontend
npm install
```

---

### Step 8: Start the Frontend Dev Server

```bash
npm run dev
```

You should see:
```
  VITE v5.x  ready in xxx ms
  ➜  Local:   http://localhost:5173/
```

---

### Step 9: Open the App

Navigate to **http://localhost:5173** in your browser.

Register a new account and you'll receive **10 free credits** automatically!

---

## 🔌 API Routes Reference

### Auth
| Method | Route | Description |
|--------|-------|-------------|
| POST | `/api/auth/register` | Register new user |
| POST | `/api/auth/login` | Login |
| GET | `/api/auth/me` | Get current user |
| PUT | `/api/auth/profile` | Update profile |

### Posts
| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/posts` | Get feed (sort, paginate) |
| POST | `/api/posts` | Create post (costs credits) |
| GET | `/api/posts/trending` | Get trending posts |
| GET | `/api/posts/:id` | Get single post |
| PUT | `/api/posts/:id/vote` | Upvote/downvote |
| PUT | `/api/posts/:id/share` | Share post |
| DELETE | `/api/posts/:id` | Delete post |

### Comments
| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/posts/:postId/comments` | Get comments (nested) |
| POST | `/api/posts/:postId/comments` | Create comment |
| PUT | `/api/posts/:postId/comments/:id` | Edit comment |
| DELETE | `/api/posts/:postId/comments/:id` | Delete comment |
| PUT | `/api/posts/:postId/comments/:id/vote` | Vote comment |

### Communities
| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/communities` | List communities |
| POST | `/api/communities` | Create community |
| GET | `/api/communities/:name` | Get community |
| PUT | `/api/communities/:id/join` | Join/leave |

### Credits
| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/credits/balance` | Get balance |
| GET | `/api/credits/transactions` | Transaction history |
| POST | `/api/credits/buy` | Buy credits |
| POST | `/api/credits/send` | Send to user |
| GET | `/api/credits/leaderboard` | Global leaderboard |

### Users
| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/users/search?q=` | Search users |
| GET | `/api/users/saved` | Get saved posts |
| GET | `/api/users/:username` | Get user profile |
| PUT | `/api/users/:id/follow` | Follow/unfollow |
| PUT | `/api/users/save/:postId` | Save/unsave post |

---

## 💳 Credit System Logic

| Action | Credits |
|--------|---------|
| New account | +10 (bonus) |
| Text post | -2 |
| Media post | -5 |
| Buy 10 credits | +10 |
| Received from user | +N |

**Flow:**
1. User registers → 10 credits added + Transaction record created
2. User creates post → Check balance → Deduct cost → Create post + Transaction
3. If insufficient credits → 400 error, post blocked

---

## 🌐 Deployment Guide

### Deploy Backend to Railway

1. Go to https://railway.app and sign in with GitHub
2. Click **"New Project"** → **"Deploy from GitHub repo"**
3. Select your repo, choose the `backend` folder
4. Add environment variables in Railway dashboard (same as `.env`)
5. Railway auto-deploys. Copy the generated URL (e.g. `https://spyner-backend.railway.app`)

### Deploy Frontend to Vercel

1. Go to https://vercel.com and sign in with GitHub
2. Click **"New Project"** → import your repo
3. Set **Root Directory** to `frontend`
4. Add environment variable: `VITE_API_URL=https://your-backend.railway.app`
5. Update `vite.config.js` proxy or use `VITE_API_URL` in api.js

### Update `frontend/src/services/api.js` for production:

```js
const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL || '/api',
  withCredentials: true,
});
```

### Deploy Backend to Render (alternative)

1. Go to https://render.com
2. New → **Web Service** → Connect GitHub repo
3. Root Directory: `backend`
4. Build command: `npm install`
5. Start command: `npm start`
6. Add all env vars

---

## 🛠 Tech Stack

| Layer | Tech |
|-------|------|
| Frontend | React 18, Vite, TailwindCSS |
| Backend | Node.js, Express.js |
| Database | MongoDB + Mongoose |
| Auth | JWT (jsonwebtoken + bcryptjs) |
| Storage | Cloudinary |
| UI | Lucide React icons, react-hot-toast |
| Feed | react-infinite-scroll-component |

---

## 🔮 Future Features to Add

- [ ] Real payment gateway (Stripe)
- [ ] WebSocket notifications (Socket.io)
- [ ] Post analytics dashboard
- [ ] Dark/light theme toggle
- [ ] Community moderation tools
- [ ] Email verification
- [ ] OAuth (Google/GitHub)
- [ ] Post scheduling
- [ ] Credit staking/rewards system
