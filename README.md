# PKT SHOPPING — React + Firebase starter

## Run locally
1. Install Node.js 20 or later.
2. Extract this project and run `npm install`.
3. Copy `.env.example` to `.env`.
4. Add your Firebase Web App configuration values to `.env`.
5. Run `npm run dev`.

## Free hosting
- Create a Firebase project and enable Authentication (Email/Password), Firestore and Storage.
- Build with `npm run build`.
- Deploy the `dist` folder to Firebase Hosting (Spark/free tier where eligible) or Vercel.

## Admin security — important
The admin screen is a starter UI. The Firestore rules require the Firebase Auth custom claim `admin: true`. Set this claim securely using a trusted Firebase Admin SDK environment (Cloud Functions or a private server); never grant admin access from browser code. Do not publish the site with permissive rules.

## Product images
The sample catalogue uses illustrative remote images. Replace them with actual PKT SHOPPING product photos. The starter admin accepts image URLs; secure Firebase Storage upload and validation should be added before production.

## Payments and orders
WhatsApp checkout opens a pre-filled order request. It does not collect payment or automatically create a verified order record. Integrate a payment provider such as Razorpay through a trusted backend before accepting online payments. Confirm delivery charges, COD policy and serviceable PIN codes before launch.

## Before launch
- Replace sample prices, product names, descriptions and images with verified business data.
- Add customer address form, persistent order creation, stock reservation, invoice and tracking.
- Configure Firebase App Check, authentication, Firestore and Storage security rules.
- Add privacy policy, terms, refund and shipping policies.
