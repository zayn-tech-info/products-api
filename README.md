# Products API

A backend REST API for a products catalogue, built to practise production-style Express structure: layered routes, controllers, models, utilities, and a dedicated database connection module.

## Features

- Product and user resources with Mongoose models and controllers
- Authentication with hashed passwords (bcrypt) and JWT stored in cookies
- Image uploads with Multer and Cloudinary storage
- Email sending with Nodemailer
- Security middleware: Helmet, rate limiting, MongoDB query sanitization, XSS cleaning, and HTTP parameter pollution protection
- CORS, cookie parsing, request logging with Morgan, and input validation

## Tech stack

- Node.js, Express
- MongoDB with Mongoose
- Cloudinary for media, Nodemailer for email
- JSON Web Tokens and bcrypt for authentication

## How it works

Requests enter through `server.js` and `app.js`, pass the security and parsing middleware, and are routed to controllers that use Mongoose models. Shared helpers live in `utils/`, configuration in `config/`, and the database connection in `db/`.

## Getting started

```bash
npm install
npm run dev
```

Set the database connection, JWT secret, Cloudinary, and email credentials in a `.env` file before starting the server.
