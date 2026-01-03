# Setup Instructions

## Prerequisites

- Node.js 18 or higher installed
- npm or yarn package manager

## Step-by-Step Setup

### 1. Install Backend Dependencies

```bash
cd backend
npm install
```

### 2. Start Backend Server

```bash
npm start
```

The backend will run on `http://localhost:5000`

You should see:
```
🚀 Backend server running on http://localhost:5000
📦 Products API: http://localhost:5000/api/products
```

### 3. Install Frontend Dependencies

Open a **new terminal window** and run:

```bash
cd frontend
npm install
```

### 4. Start Frontend Application

```bash
npm run dev
```

The frontend will run on `http://localhost:3000`

### 5. Open in Browser

Navigate to: **http://localhost:3000**

## Troubleshooting

### Backend not starting?

- Check if port 5000 is already in use
- Make sure you're in the `backend` directory
- Verify Node.js is installed: `node --version`

### Frontend can't connect to backend?

- Make sure backend is running on port 5000
- Check browser console for errors
- Verify CORS is enabled in backend

### Dependency installation fails?

- Delete `node_modules` folder
- Delete `package-lock.json`
- Run `npm install` again

### React version conflict?

The frontend uses React 18.2.0 (compatible with Next.js 14). If you see version conflicts:
- Make sure you're using the correct `package.json` in the frontend folder
- Run `npm install` in the frontend directory

## Testing the Setup

1. **Backend Health Check**: Visit `http://localhost:5000/health`
   - Should return: `{"status":"OK","message":"Backend API is running"}`

2. **Backend Products API**: Visit `http://localhost:5000/api/products`
   - Should return JSON array with 20 products

3. **Frontend**: Visit `http://localhost:3000`
   - Should display the NEONKICKS product listing page
   - Products should load from the backend API

## Development Workflow

1. Keep backend server running in one terminal
2. Keep frontend dev server running in another terminal
3. Make changes to frontend - it will auto-reload
4. Make changes to backend - restart the server

## Production Build

### Frontend
```bash
cd frontend
npm run build
npm start
```

### Backend
```bash
cd backend
npm start
```

## Environment Variables (Optional)

### Frontend `.env.local`
```
NEXT_PUBLIC_API_URL=http://localhost:5000
```

### Backend
The backend uses port 5000 by default. To change:
```bash
PORT=3001 npm start
```

