# LandMap AI - Web Application

## Quick Start

```bash
cd landmap-ai

# Install dependencies
npm install

# Start development server
npm run dev
```

Open http://localhost:5173 in your browser.

## Build for Production

```bash
npm run build
npm run preview
```

The `dist/` folder can be deployed to any static hosting (Vercel, Netlify, etc.)

---

## Configuration

### Google Maps API Key
1. Go to https://console.cloud.google.com
2. Enable **Maps JavaScript API**
3. Create an API key
4. In `src/pages/MapPage.tsx`, replace `YOUR_GOOGLE_MAPS_API_KEY`

Or use environment variable:
```env
VITE_GOOGLE_MAPS_KEY=your_key_here
```

### CMI Payment Gateway
1. Register with CMI: https://www.cmi.co.ma
2. Get: Merchant ID, Store Key, Client ID
3. Set server environment variables (see server/README)
4. Set API URL:
```env
VITE_API_URL=https://your-server.com
```

---

## Project Structure

```
landmap-ai/
├── index.html
├── package.json
├── vite.config.ts
├── tailwind.config.js
├── tsconfig.json
├── src/
│   ├── main.tsx              # Entry point
│   ├── App.tsx               # Router setup
│   ├── index.css             # Global styles + Tailwind
│   ├── i18n/
│   │   └── index.ts          # i18next config (AR/FR/EN)
│   ├── components/
│   │   ├── Layout.tsx        # Responsive layout with sidebar + bottom nav
│   │   └── VoiceInput.tsx    # Speech-to-text modal (Web Speech API)
│   ├── pages/
│   │   ├── MapPage.tsx       # Main map + polygon + area calculation
│   │   ├── ProjectsPage.tsx  # Saved projects grid
│   │   ├── ReportPage.tsx    # Report preview
│   │   ├── SettingsPage.tsx  # Language + account settings
│   │   ├── SubscriptionPage.tsx # Subscription plan (490 MAD)
│   │   ├── PaymentPage.tsx   # CMI payment flow
│   │   └── Viewer3D.tsx      # Three.js 3D land viewer (QR route)
│   ├── services/
│   │   ├── pdfGenerator.ts   # jsPDF report generation
│   │   └── cmiPayment.ts     # CMI API client
│   └── utils/
│       └── geometry.ts       # Area/perimeter calculations
└── server/
    ├── package.json
    └── cmiServer.ts          # Express backend for CMI
```

---

## Features

| Feature | Technology |
|---------|-----------|
| Maps + Polygon | Google Maps JavaScript API |
| Area Calculation | Spherical Excess Method (Haversine) |
| Multi-language | i18next (AR/FR/EN), Western numerals |
| Voice Input | Web Speech API |
| PDF Reports | jsPDF + QRCode generation |
| 3D View | Three.js + OrbitControls |
| Payment | CMI gateway (redirect flow) |
| Responsive | Tailwind CSS (mobile-first) |

## Device Support

- Desktop (all modern browsers)
- Tablet (iPad, Android tablets)
- Mobile (iPhone, Android phones)
- PWA-ready (add manifest.json for install)
