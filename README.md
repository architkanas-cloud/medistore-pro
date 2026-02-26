# 🏥 MediStore Pro

Online Medical Store Management System — React + Firebase + Vercel

## Features
- **3 user roles**: Admin, Staff, Customer
- **Products**: Add/edit/delete medicines, cosmetics, healthcare items
- **Inventory**: Real-time stock tracking with low-stock alerts
- **Billing / POS**: Cart system with GST, discount, invoice saved to Firestore
- **Orders**: Track order status, update from staff panel
- **Users**: Admin can manage roles and activate/deactivate users

## Tech Stack
- **Frontend**: React 18 + Vite + React Router v6
- **Database**: Firebase Firestore (real-time)
- **Auth**: Firebase Authentication
- **Hosting**: Vercel (with `vercel.json` SPA rewrites)

---

## 🚀 Setup in 5 Steps

### 1. Clone & Install
```bash
git clone https://github.com/YOUR_USERNAME/medistore-pro
cd medistore-pro
npm install
```

### 2. Create Firebase Project
1. Go to [console.firebase.google.com](https://console.firebase.google.com)
2. Create project → **medistore-pro**
3. Enable **Firestore Database** (test mode to start)
4. Enable **Authentication** → Email/Password
5. Go to Project Settings → Your Apps → **Add Web App**
6. Copy the `firebaseConfig` values

### 3. Add Environment Variables
```bash
cp .env.example .env.local
# Fill in your Firebase values in .env.local
```

### 4. Deploy Firestore Rules
```bash
npm install -g firebase-tools
firebase login
firebase init firestore   # select your project
firebase deploy --only firestore:rules,firestore:indexes
```

### 5. Deploy to Vercel
```bash
# Option A — via GitHub (recommended)
git push origin main
# Then: vercel.com → New Project → Import repo
# Add all VITE_FIREBASE_* environment variables in Vercel dashboard

# Option B — Vercel CLI
npm install -g vercel
vercel --prod
```

---

## 🔐 First Admin Setup

After deploying, register a user normally. Then:

1. Go to Firebase Console → Firestore → `users` collection
2. Find your user document
3. Change `role` field from `"customer"` to `"admin"`
4. Log out and log back in — you now have admin access

---

## 📁 Project Structure

```
src/
├── components/
│   ├── Layout.jsx      ← App shell (sidebar + topbar)
│   ├── Sidebar.jsx     ← Navigation by role
│   ├── Modal.jsx       ← Reusable modal
│   └── Toast.jsx       ← Notification toasts
├── context/
│   ├── AuthContext.jsx ← Firebase auth state
│   └── CartContext.jsx ← Shopping cart state
├── hooks/
│   └── useToast.js
├── pages/
│   ├── Login.jsx       ← Auth (login + register)
│   ├── Dashboard.jsx   ← Home / overview
│   ├── Products.jsx    ← Product catalog + CRUD
│   ├── Billing.jsx     ← POS system
│   ├── Orders.jsx      ← Order management
│   ├── Inventory.jsx   ← Stock tracking
│   └── Users.jsx       ← User management (admin only)
├── services/
│   ├── firebase.js     ← Firebase init
│   ├── auth.js         ← Auth helpers
│   └── db.js           ← Firestore CRUD helpers
└── App.jsx             ← Routes + providers
```

---

## 🔑 Environment Variables

| Variable | Description |
|----------|-------------|
| `VITE_FIREBASE_API_KEY` | Firebase API key |
| `VITE_FIREBASE_AUTH_DOMAIN` | `your-project.firebaseapp.com` |
| `VITE_FIREBASE_PROJECT_ID` | Your Firebase project ID |
| `VITE_FIREBASE_STORAGE_BUCKET` | `your-project.appspot.com` |
| `VITE_FIREBASE_MESSAGING_SENDER_ID` | Sender ID |
| `VITE_FIREBASE_APP_ID` | App ID |

---

## Local Development

```bash
npm run dev      # Start dev server at http://localhost:5173
npm run build    # Build for production → /dist
npm run preview  # Preview production build locally
```
