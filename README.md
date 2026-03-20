# Chain-Check: Consumer Safety & Product Authenticity Verification

A comprehensive full-stack web application for verifying product authenticity and protecting consumers from counterfeit goods.

## 🎯 Project Overview

Chain-Check is a hackathon project focused on consumer safety and product authenticity verification. The platform empowers consumers to verify products before purchasing through multiple verification methods including QR code scanning, AI-powered review analysis, logo verification, and community-driven reporting.

## ✨ Features

### 🔍 Verification Tools
- **QR Code Scanner**: Scan product QR codes for instant verification
- **AI Review Analyzer**: Detect fake reviews using OpenAI-powered analysis
- **Logo Verification**: Compare product logos with authentic brand logos
- **Product Search**: Search database for products and sellers
- **Trust Score Calculator**: AI-powered product trust ratings

### 📢 Community Features
- **Report System**: Report suspicious or counterfeit products
- **Complaint Generator**: Generate professional complaints to authorities
- **Warning System**: Display alerts for products with multiple reports

### 📚 Educational Content
- Consumer Safety Information
- Why Consumer Safety Matters
- Consumer Protection Laws in India
- Prevention Guide
- How Chain-Check Works
- User Guide
- Tools & Features Overview

## 🛠️ Tech Stack

### Frontend
- **React.js** with TypeScript
- **Tailwind CSS** for styling
- **React Router** for navigation
- **Firebase Authentication** (Google OAuth)
- **html5-qrcode** for QR scanning
- **Lucide React** for icons

### Backend
- **Node.js** with Express
- **Firebase Firestore** (database)
- **Firebase Storage** (file storage)
- **OpenAI API** for review analysis
- **Multer** for file uploads

## 📋 Prerequisites

Before you begin, ensure you have the following installed:
- Node.js (v16 or higher)
- npm or pnpm package manager
- Firebase account
- OpenAI API account (for review analysis)

## 🚀 Installation & Setup

### 1. Clone the Repository
```bash
git clone <repository-url>
cd chain-check
```

### 2. Frontend Setup

#### Install Dependencies
```bash
pnpm install
```

#### Configure Firebase
1. Create a Firebase project at [Firebase Console](https://console.firebase.google.com/)
2. Enable Google Authentication in Firebase Console
3. Create a Firestore database
4. Enable Firebase Storage
5. Update `src/config/firebase.ts` with your Firebase credentials:

```typescript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT_ID.appspot.com",
  messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

#### Run Frontend Development Server
```bash
pnpm run dev
```

The frontend will be available at `http://localhost:5173`

### 3. Backend Setup

#### Navigate to Backend Directory
```bash
cd backend
```

#### Install Dependencies
```bash
npm install
```

#### Configure Environment Variables
1. Copy `.env.example` to `.env`:
```bash
cp .env.example .env
```

2. Update `.env` with your credentials:
```env
PORT=5000
OPENAI_API_KEY=your_openai_api_key_here
FIREBASE_STORAGE_BUCKET=your-project-id.appspot.com
```

#### Download Firebase Service Account Key
1. Go to Firebase Console → Project Settings → Service Accounts
2. Click "Generate New Private Key"
3. Save the JSON file as `serviceAccountKey.json` in the `backend` folder
4. **IMPORTANT**: Add `serviceAccountKey.json` to `.gitignore`

#### Run Backend Server
```bash
npm start
```

For development with auto-reload:
```bash
npm run dev
```

The backend will be available at `http://localhost:5001`

## 🗄️ Firebase Firestore Database Structure

### Collections

#### `products`
```javascript
{
  productID: string,
  productName: string,
  brand: string,
  batchNumber: string,
  manufacturingDate: string,
  expiryDate: string,
  factoryLocation: string,
  officialLogoImage: string,
  qrCodeID: string,
  authenticity: "verified" | "suspicious" | "unknown"
}
```

#### `reports`
```javascript
{
  productName: string,
  sellerName: string,
  description: string,
  purchaseLink: string?,
  reportedBy: string,
  images: {
    productImage: string?,
    proofImage: string?
  },
  timestamp: Timestamp,
  status: "pending" | "reviewed" | "resolved"
}
```

### Creating Sample Data

Add sample products to Firestore:

```javascript
// In Firebase Console → Firestore Database
// Create a new document in "products" collection
{
  productID: "PROD-2024-001",
  productName: "Premium Organic Tea 250g",
  brand: "Nature's Finest",
  batchNumber: "BT2024-03567",
  manufacturingDate: "2024-01-15",
  expiryDate: "2026-01-14",
  factoryLocation: "Darjeeling, West Bengal, India",
  officialLogoImage: "https://example.com/logo.png",
  qrCodeID: "QR-2024-001",
  authenticity: "verified"
}
```

## 🔧 API Endpoints

### Product Verification
```
GET /api/products/:productId
```

### Review Analysis
```
POST /api/analyze-reviews
Body: { reviews: string }
```

### Logo Verification
```
POST /api/verify-logo
Body: FormData with 'image' and 'brand'
```

### Product Search
```
GET /api/search?query=product&type=product
```

### Submit Report
```
POST /api/reports
Body: FormData with report details and images
```

### Get Reports
```
GET /api/reports?productName=&sellerName=
```

### Trust Score
```
GET /api/trust-score/:productId
```

## 🌐 Deployment

### Frontend Deployment (Vercel)

1. Install Vercel CLI:
```bash
npm i -g vercel
```

2. Deploy:
```bash
vercel
```

3. Follow the prompts and set environment variables in Vercel dashboard

### Backend Deployment (Heroku)

1. Install Heroku CLI
2. Create Heroku app:
```bash
heroku create chain-check-api
```

3. Set environment variables:
```bash
heroku config:set OPENAI_API_KEY=your_key
heroku config:set FIREBASE_STORAGE_BUCKET=your_bucket
```

4. Deploy:
```bash
git subtree push --prefix backend heroku main
```

### Alternative: Railway, Render, or DigitalOcean

The backend can be deployed to any Node.js hosting platform. Make sure to:
- Set all environment variables
- Upload the Firebase service account key securely
- Configure CORS for your frontend domain

## 📱 Usage Guide

### For Consumers

1. **Sign In**: Use Google OAuth to create an account
2. **Scan Products**: Use QR Scanner to verify products before purchase
3. **Check Reviews**: Paste product reviews into the AI analyzer
4. **Verify Logos**: Upload product photos to compare with authentic logos
5. **Search Database**: Look up products and sellers before buying
6. **Report Fakes**: Submit reports about suspicious products
7. **Generate Complaints**: Create formal complaints to send to authorities

### For Administrators

1. Add verified products to Firestore database
2. Upload official brand logos to Firebase Storage
3. Review consumer reports
4. Maintain and update the product database

## 🔐 Security Considerations

- Never commit `serviceAccountKey.json` to version control
- Store API keys in environment variables
- Implement rate limiting on API endpoints
- Validate all user inputs
- Use Firebase Security Rules for database access control
- Enable CORS only for trusted domains

## 🧪 Testing

### Frontend Testing
```bash
pnpm run build
```

### Backend Testing
```bash
npm test
```

Test the API endpoints using tools like Postman or curl.

## 📄 License

This project is licensed under the MIT License.

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 📧 Contact & Support

For questions or issues, please open a GitHub issue or contact the development team.

## 🙏 Acknowledgments

- OpenAI for AI-powered review analysis
- Firebase for backend infrastructure
- React and Tailwind CSS communities
- Consumer protection organizations in India

## 📊 Future Enhancements

- Blockchain integration for tamper-proof product records
- Mobile app versions (iOS and Android)
- Multi-language support
- Advanced machine learning for logo verification
- Integration with e-commerce platforms
- Real-time notifications for product alerts
- Crowdsourced verification network
- API for third-party integrations

---

Built with ❤️ for a safer marketplace
