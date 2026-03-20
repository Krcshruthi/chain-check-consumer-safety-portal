# Chain-Check Setup Guide

Detailed step-by-step instructions to set up Chain-Check on your local machine.

## Prerequisites Checklist

- [ ] Node.js v16+ installed
- [ ] npm or pnpm package manager
- [ ] Git installed
- [ ] Code editor (VS Code recommended)
- [ ] Firebase account created
- [ ] OpenAI account created
- [ ] Terminal/Command Prompt access

## Part 1: Firebase Setup (30 minutes)

### Step 1: Create Firebase Project

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Click "Add project"
3. Enter project name: "chain-check" (or your preferred name)
4. Disable Google Analytics (optional for hackathon)
5. Click "Create project"

### Step 2: Enable Authentication

1. In Firebase Console, click "Authentication" in the left sidebar
2. Click "Get started"
3. Click "Sign-in method" tab
4. Enable "Google" provider:
   - Toggle the "Google" option
   - Set a project support email
   - Click "Save"

### Step 3: Create Firestore Database

1. Click "Firestore Database" in the left sidebar
2. Click "Create database"
3. Select "Start in test mode" (change later for production)
4. Choose your region (closest to you)
5. Click "Enable"

### Step 4: Enable Storage

1. Click "Storage" in the left sidebar
2. Click "Get started"
3. Accept default security rules
4. Choose same region as Firestore
5. Click "Done"

### Step 5: Get Firebase Configuration

1. Click the gear icon next to "Project Overview"
2. Click "Project settings"
3. Scroll down to "Your apps"
4. Click the web icon (`</>`)
5. Register app with nickname "chain-check-web"
6. Copy the `firebaseConfig` object
7. Save this for later (you'll paste it in the code)

### Step 6: Generate Service Account Key

1. In Firebase Console, go to Project Settings
2. Click "Service accounts" tab
3. Click "Generate new private key"
4. Click "Generate key"
5. Save the downloaded JSON file
6. Rename it to `serviceAccountKey.json`
7. Move it to the `backend` folder
8. **IMPORTANT**: Do NOT commit this file to Git

## Part 2: OpenAI Setup (10 minutes)

### Step 1: Create OpenAI Account

1. Go to [OpenAI Platform](https://platform.openai.com/)
2. Sign up or log in
3. Verify your email address

### Step 2: Get API Key

1. Click your profile icon (top right)
2. Select "View API keys"
3. Click "Create new secret key"
4. Name it "chain-check-api"
5. Copy the key (you won't see it again!)
6. Save it securely

### Step 3: Add Credits (if needed)

1. Go to "Billing" in the left sidebar
2. Add payment method
3. Add at least $5 credit for testing

## Part 3: Frontend Setup (15 minutes)

### Step 1: Clone and Install

```bash
# Clone the repository
git clone <repository-url>
cd chain-check

# Install dependencies
pnpm install
```

### Step 2: Configure Firebase

Open `src/config/firebase.ts` and replace the configuration:

```typescript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY_FROM_FIREBASE",
  authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT_ID.appspot.com",
  messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

### Step 3: Run Development Server

```bash
pnpm run dev
```

Open browser to `http://localhost:5173`

## Part 4: Backend Setup (20 minutes)

### Step 1: Navigate and Install

```bash
cd backend
npm install
```

### Step 2: Create Environment File

```bash
cp .env.example .env
```

Edit `.env`:

```env
PORT=5000
OPENAI_API_KEY=sk-your-actual-openai-key-here
FIREBASE_STORAGE_BUCKET=your-project-id.appspot.com
```

### Step 3: Add Service Account Key

1. Copy `serviceAccountKey.json` to the `backend` folder
2. Verify the file is in `.gitignore`

### Step 4: Run Backend Server

```bash
npm start
```

For development with auto-reload:
```bash
npm run dev
```

Server should start on `http://localhost:5001`

### Step 5: Test Backend

Open a browser or use curl:
```bash
curl http://localhost:5001/api/health
```

Should return:
```json
{"status":"ok","message":"Chain-Check API is running"}
```

## Part 5: Database Setup (15 minutes)

### Add Sample Products

1. Go to Firebase Console → Firestore Database
2. Create a new collection: `products`
3. Add a document with auto ID
4. Add fields:

```
productID: "PROD-2024-001"
productName: "Premium Wireless Earbuds"
brand: "TechBrand Pro"
batchNumber: "BT2024-05432"
manufacturingDate: "2024-02-01"
expiryDate: "2027-02-01"
factoryLocation: "Bangalore, Karnataka, India"
authenticity: "verified"
qrCodeID: "QR-2024-001"
```

5. Add 2-3 more sample products

### Set Up Firestore Security Rules

1. Go to Firestore Database → Rules
2. Replace with:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Allow read access to products
    match /products/{productId} {
      allow read: if true;
      allow write: if request.auth != null;
    }

    // Allow authenticated users to create reports
    match /reports/{reportId} {
      allow read: if true;
      allow create: if request.auth != null;
      allow update, delete: if request.auth != null;
    }
  }
}
```

3. Click "Publish"

### Set Up Storage Security Rules

1. Go to Storage → Rules
2. Replace with:

```javascript
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /logos/{allPaths=**} {
      allow read: if true;
      allow write: if request.auth != null;
    }

    match /reports/{allPaths=**} {
      allow read: if true;
      allow write: if request.auth != null;
    }
  }
}
```

3. Click "Publish"

## Part 6: Testing the Application (10 minutes)

### Test Authentication

1. Open frontend: `http://localhost:5173`
2. Click "Sign In"
3. Sign in with your Google account
4. Verify redirect to Dashboard

### Test QR Scanner

1. Navigate to Dashboard → QR Scanner
2. Allow camera access
3. Generate a test QR code:
   - Go to [QR Code Generator](https://www.qr-code-generator.com/)
   - Enter text: "PROD-2024-001"
   - Scan with your app
4. Verify product details appear

### Test Review Analyzer

1. Navigate to Dashboard → Review Analyzer
2. Paste sample reviews:
```
Review 1: Great product! Works perfectly.
Review 2: Excellent quality and fast shipping.
Review 3: Best purchase ever made!
Review 4: Amazing value for money.
```
3. Click "Analyze"
4. Verify AI analysis appears

### Test Logo Verifier

1. Navigate to Dashboard → Logo Verifier
2. Select a brand (e.g., "Apple")
3. Upload any product image
4. Verify similarity score appears

### Test Report System

1. Navigate to Dashboard → Report Product
2. Fill in all fields
3. Submit report
4. Check Firestore to verify report was saved

## Troubleshooting

### Frontend Issues

**Error: Module not found**
```bash
rm -rf node_modules package-lock.json
pnpm install
```

**Error: Firebase not configured**
- Verify `firebase.ts` has correct credentials
- Check Firebase Console → Project Settings

**Camera not working for QR Scanner**
- Check browser permissions
- Use HTTPS or localhost only
- Try a different browser

### Backend Issues

**Error: Cannot find module 'serviceAccountKey.json'**
- Ensure file exists in `backend/` folder
- Check file name is exactly `serviceAccountKey.json`

**Error: OpenAI API key invalid**
- Verify API key in `.env` file
- Check OpenAI dashboard for key status
- Ensure no extra spaces in `.env`

**Error: Firebase permission denied**
- Update Firestore security rules
- Check Firebase authentication is working

**Port already in use**
```bash
# Kill process on port 5000 (Mac/Linux)
lsof -ti:5000 | xargs kill -9

# Windows
netstat -ano | findstr :5000
taskkill /PID <PID> /F
```

### Database Issues

**Products not appearing**
- Check Firestore console for data
- Verify collection name is exactly `products`
- Check network tab in browser DevTools

**Reports not saving**
- Check authentication is working
- Verify Firestore security rules
- Check browser console for errors

## Next Steps

Once everything is working:

1. **Add More Sample Data**
   - Create 10+ products in Firestore
   - Test with different scenarios

2. **Customize Branding**
   - Update colors in Tailwind config
   - Change logo and app name

3. **Deploy**
   - Follow deployment guide in README.md
   - Set up production environment variables

4. **Security**
   - Update Firestore rules for production
   - Enable Firebase App Check
   - Add rate limiting to backend

## Getting Help

If you encounter issues:

1. Check browser console for errors (F12)
2. Check backend terminal for errors
3. Review Firebase Console logs
4. Verify all environment variables are set
5. Ensure all services are running

## Success Checklist

- [ ] Frontend running on localhost:5173
- [ ]The backend will be running on `http://localhost:5001`.
- [ ] Can sign in with Google
- [ ] Can scan QR codes
- [ ] Can analyze reviews
- [ ] Can verify logos
- [ ] Can search products
- [ ] Can submit reports
- [ ] Can generate complaints
- [ ] Database has sample products

Congratulations! Your Chain-Check application is now fully set up and running! 🎉
