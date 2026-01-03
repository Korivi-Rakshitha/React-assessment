# NEONKICKS Backend API

Express.js backend API serving product data for the NEONKICKS e-commerce application.

## Features

- ✅ **RESTful API**: Clean REST endpoints for products
- ✅ **CORS Enabled**: Allows frontend to make requests
- ✅ **Product Data**: Contains 20 products with full details
- ✅ **Simple & Fast**: Lightweight Express server

## Tech Stack

- **Express.js**: Web framework for Node.js
- **CORS**: Cross-Origin Resource Sharing middleware

## Prerequisites

- Node.js 18+ installed
- npm or yarn package manager

## Installation

1. Navigate to the backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Start the server:
```bash
npm start
```

The server will run on `http://localhost:5000`

## API Endpoints

### Get All Products
```
GET /api/products
```

**Response:**
```json
[
  {
    "id": 1,
    "title": "Product Name",
    "price": 109.95,
    "description": "Product description",
    "category": "men's clothing",
    "image": "https://...",
    "rating": {
      "rate": 3.9,
      "count": 120
    }
  },
  ...
]
```

### Get Single Product
```
GET /api/products/:id
```

**Response:**
```json
{
  "id": 1,
  "title": "Product Name",
  "price": 109.95,
  "description": "Product description",
  "category": "men's clothing",
  "image": "https://...",
  "rating": {
    "rate": 3.9,
    "count": 120
  }
}
```

### Health Check
```
GET /health
```

**Response:**
```json
{
  "status": "OK",
  "message": "Backend API is running"
}
```

## Product Data

The API serves 20 products across different categories:
- Men's Clothing (4 products)
- Women's Clothing (6 products)
- Jewelery (4 products)
- Electronics (6 products)

## Configuration

The server runs on port 5000 by default. You can change this by setting the `PORT` environment variable:

```bash
PORT=3001 npm start
```

## Development

For development with auto-reload, you can use `nodemon`:

```bash
npm install -g nodemon
nodemon server.js
```

## Deployment

### Heroku

1. Create a `Procfile`:
```
web: node server.js
```

2. Deploy:
```bash
heroku create
git push heroku main
```

### Railway/Render

1. Set the start command: `node server.js`
2. Set the port: Use environment variable `PORT`
3. Deploy from GitHub

## CORS Configuration

The API is configured to allow requests from:
- `http://localhost:3000` (Frontend development)
- Any origin (for production flexibility)

To restrict CORS, modify the `cors()` configuration in `server.js`.

## Error Handling

- **404**: Product not found returns `{ error: 'Product not found' }`
- **500**: Server errors are caught and logged

## License

This project is created for assessment purposes.

