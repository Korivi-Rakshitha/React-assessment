# NEONKICKS E-Commerce Application

A full-stack e-commerce application with separate frontend and backend, built with Next.js (React) and Express.js.

## 📁 Project Structure

```
assessment/
├── frontend/          # Next.js React application
│   ├── components/    # React components
│   ├── pages/        # Next.js pages with SSR
│   ├── styles/       # CSS modules
│   └── package.json
│
└── backend/          # Express.js API server
    ├── server.js     # API server with product data
    └── package.json
```

## 🚀 Quick Start

### 1. Start Backend Server

```bash
cd backend
npm install
npm start
```

Backend will run on `http://localhost:5000`

### 2. Start Frontend Application

Open a new terminal:

```bash
cd frontend
npm install
npm run dev
```

Frontend will run on `http://localhost:3000`

## 📋 Features

### Frontend
- ✅ Server-Side Rendering (SSR) with Next.js
- ✅ Responsive design (Desktop, Tablet, Mobile)
- ✅ SEO optimized (Meta tags, Schema markup, H1/H2 tags)
- ✅ Product filtering and search
- ✅ Clean component architecture
- ✅ CSS Modules for styling

### Backend
- ✅ RESTful API with Express.js
- ✅ CORS enabled for frontend communication
- ✅ 20 products with full details
- ✅ Health check endpoint

## 🛠️ Tech Stack

**Frontend:**
- Next.js 14
- React 18
- CSS Modules

**Backend:**
- Express.js
- CORS middleware

## 📦 API Endpoints

- `GET /api/products` - Get all products
- `GET /api/products/:id` - Get single product
- `GET /health` - Health check

## 🌐 Deployment

### Frontend (Netlify/Vercel)
1. Push frontend code to GitHub
2. Connect to Netlify/Vercel
3. Set environment variable: `NEXT_PUBLIC_API_URL=<backend-url>`
4. Deploy

### Backend (Heroku/Railway/Render)
1. Push backend code to GitHub
2. Connect to hosting platform
3. Set start command: `node server.js`
4. Deploy

## 📱 Responsive Design

- **Desktop**: 1024px+ (4 column grid)
- **Tablet**: 768px - 1023px (3 column grid)
- **Mobile**: < 768px (2 column grid)

## 🔍 SEO Features

- Page title and meta description
- Open Graph tags
- JSON-LD schema markup
- Semantic HTML
- Image alt text

## 📝 Notes

- Frontend uses React 18 (compatible with Next.js 14)
- Backend serves product data from the provided JSON
- Both frontend and backend are production-ready

## 📄 License

Created for assessment purposes.

