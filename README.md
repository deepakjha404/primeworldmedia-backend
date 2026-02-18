# Prime World Media - Backend API

A robust RESTful API backend for Prime World Media, built with Node.js and Express, providing news content management, user authentication, media processing, and administrative functionalities.

## 🌟 Features

### Core Functionality
- **RESTful API** - Clean, well-documented REST endpoints
- **JWT Authentication** - Secure token-based authentication and authorization
- **File Upload & Media Processing** - Image/video upload with automatic optimization and CDN integration
- **Admin Dashboard API** - Comprehensive admin endpoints for content and user management
- **Email Notifications** - Automated email system for user engagement and notifications
- **SMS Integration** - SMS notifications and alerts via Twilio/AWS SNS

### Additional Features
- **Role-Based Access Control (RBAC)** - Admin, Editor, and User roles
- **Internationalization (i18n)** - Multi-language support for global audience
- **Content Management** - CRUD operations for articles, categories, and tags
- **Search & Filtering** - Advanced search with pagination and filters
- **Rate Limiting** - API throttling to prevent abuse
- **Logging & Monitoring** - Request logging and error tracking
- **Data Validation** - Input sanitization and validation with TypeScript types

## 🛠️ Tech Stack

- **Runtime:** Node.js (v18+)
- **Language:** TypeScript
- **Framework:** Express.js
- **Database:** MongoDB with Mongoose ODM
- **Authentication:** JWT (JSON Web Tokens)
- **File Storage:** AWS S3 / Local Storage / Cloudinary
- **Email Service:** Nodemailer / SendGrid
- **SMS Service:** Twilio / AWS SNS
- **Validation:** Joi / Express-validator
- **Security:** Helmet, CORS, bcrypt
- **Image Processing:** Sharp / Multer
- **Internationalization:** i18n
- **Documentation:** Swagger / Postman
- **Testing:** Jest + Supertest

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v18.0.0 or higher)
- **npm** (v9.0.0 or higher) or **yarn**
- **TypeScript** (installed globally or as dev dependency)
- **MongoDB** (v6.0 or higher) - Local or Cloud (MongoDB Atlas)
- **Git**

**Recommended:**
- Basic knowledge of TypeScript
- Postman or similar API testing tool
- MongoDB Compass for database management

## 🚀 Getting Started

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-org/primeworldmedia-backend.git
   cd primeworldmedia-backend
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Set up environment variables**
   
   Create a `.env` file in the root directory:
   ```env
   # Server Configuration
   NODE_ENV=development
   PORT=5000
   API_VERSION=v1
   
   # Database
   MONGODB_URI=mongodb://localhost:27017/primeworldmedia
   # Or for MongoDB Atlas:
   # MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/primeworldmedia
   
   # JWT Authentication
   JWT_SECRET=your_super_secret_jwt_key_change_this_in_production
   JWT_EXPIRE=7d
   JWT_REFRESH_SECRET=your_refresh_token_secret
   JWT_REFRESH_EXPIRE=30d
   
   # Email Configuration (SendGrid)
   EMAIL_SERVICE=SendGrid
   EMAIL_USERNAME=apikey
   EMAIL_PASSWORD=your_sendgrid_api_key
   EMAIL_FROM=noreply@primeworldmedia.com
   EMAIL_FROM_NAME=Prime World Media
   
   # Or for Gmail/SMTP:
   # EMAIL_SERVICE=gmail
   # EMAIL_USERNAME=your-email@gmail.com
   # EMAIL_PASSWORD=your-app-password
   
   # File Upload & Storage
   FILE_UPLOAD_PATH=./public/uploads
   MAX_FILE_SIZE=10485760
   
   # AWS S3 (Optional)
   AWS_ACCESS_KEY_ID=your_aws_access_key
   AWS_SECRET_ACCESS_KEY=your_aws_secret_key
   AWS_REGION=us-east-1
   AWS_BUCKET_NAME=primeworldmedia-uploads
   
   # Cloudinary (Alternative to S3)
   # CLOUDINARY_CLOUD_NAME=your_cloud_name
   # CLOUDINARY_API_KEY=your_api_key
   # CLOUDINARY_API_SECRET=your_api_secret
   
   # Frontend URL (for CORS)
   CLIENT_URL=http://localhost:3000
   
   # Rate Limiting
   RATE_LIMIT_WINDOW=15
   RATE_LIMIT_MAX_REQUESTS=100
   
   # Admin Credentials (Initial Setup)
   ADMIN_EMAIL=admin@primeworldmedia.com
   ADMIN_PASSWORD=Admin@123
   ```

4. **Start MongoDB** (if running locally)
   ```bash
   mongod
   ```

5. **Run database seeder** (optional - adds sample data)
   ```bash
   npm run seed
   ```

6. **Start the development server**
   ```bash
   npm run dev
   # or
   yarn dev
   ```
   
   The TypeScript files will be automatically compiled and the server will restart on changes.

7. **API will be available at**
   ```
   http://localhost:5000/api/v1
   ```

## 📁 Project Structure

```
primeworldmedia-backend/
├── dist/                # Compiled TypeScript output
├── lib/                 # Library and shared code
│   ├── dto/            # Data Transfer Objects
│   ├── enums/          # Enumerations and constants
│   ├── http-response/  # HTTP response handlers
│   ├── i18n/           # Internationalization
│   ├── mailer/         # Email service configuration
│   ├── models/         # Database models (Mongoose)
│   ├── schemas/        # Validation schemas
│   ├── sms/            # SMS service integration
│   └── utils/          # Utility functions
├── node_modules/        # Dependencies
├── src/                 # Source code
│   ├── dao/            # Data Access Objects
│   ├── middlewares/    # Express middlewares
│   ├── routes/         # API route definitions
│   ├── static/         # Static files
│   ├── utils/          # Helper utilities
│   ├── views/          # View templates (EJS/Pug)
│   └── index.ts        # Application entry point
├── uploads/             # Uploaded media files
├── .env                 # Environment variables (not in git)
├── .env.api.example     # Example env file
├── .gitignore          # Git ignore rules
├── package-lock.json   # Locked dependencies
├── package.json        # Project dependencies and scripts
├── README.md           # This file
└── tsconfig.json       # TypeScript configuration
```

## 🏗️ Architectural Patterns

This project follows several design patterns for better code organization and maintainability:

### DTO (Data Transfer Objects)
Located in `lib/dto/`, DTOs are used to define the shape of data transferred between layers:
- Request DTOs: Validate incoming API requests
- Response DTOs: Structure API responses
- Ensures type safety and data consistency

### DAO (Data Access Objects)
Located in `src/dao/`, DAOs abstract database operations:
- Separates business logic from data access
- Provides a clean interface for database queries
- Makes testing and maintenance easier

### Layered Architecture
```
Routes → Middlewares → Controllers → DAOs → Models → Database
```

### Key Features
- **Type Safety**: Full TypeScript support with strict mode
- **Validation**: Schema-based validation (Joi/class-validator)
- **Internationalization**: Multi-language support via i18n
- **Response Handlers**: Standardized HTTP responses
- **Error Handling**: Centralized error management

## 🔧 Available Scripts

```bash
# Development
npm run dev          # Start development server with ts-node-dev/nodemon
npm start            # Start production server (compiled)

# Building
npm run build        # Compile TypeScript to JavaScript
npm run watch        # Watch mode compilation

# Database
npm run seed         # Seed database with sample data
npm run seed:destroy # Clear all data from database

# Testing
npm test             # Run tests
npm run test:watch   # Run tests in watch mode
npm run test:coverage # Generate coverage report

# Linting & Formatting
npm run lint         # Run ESLint
npm run lint:fix     # Fix ESLint errors
npm run format       # Format code with Prettier

# Type checking
npm run type-check   # Run TypeScript compiler check
```

## 🔐 Authentication

### User Registration
```http
POST /api/v1/auth/register
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "SecurePass123",
  "role": "user"
}
```

### User Login
```http
POST /api/v1/auth/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "SecurePass123"
}

Response:
{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "123",
    "name": "John Doe",
    "email": "john@example.com",
    "role": "user"
  }
}
```

### Protected Routes
Use the token in the Authorization header:
```http
GET /api/v1/users/profile
Authorization: Bearer YOUR_JWT_TOKEN
```

## 📡 API Endpoints

### Authentication
| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| POST | `/api/v1/auth/register` | Register new user | Public |
| POST | `/api/v1/auth/login` | Login user | Public |
| POST | `/api/v1/auth/logout` | Logout user | Private |
| POST | `/api/v1/auth/forgot-password` | Request password reset | Public |
| PUT | `/api/v1/auth/reset-password/:token` | Reset password | Public |
| GET | `/api/v1/auth/me` | Get current user | Private |

### Articles
| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| GET | `/api/v1/articles` | Get all articles | Public |
| GET | `/api/v1/articles/:id` | Get single article | Public |
| POST | `/api/v1/articles` | Create article | Admin/Editor |
| PUT | `/api/v1/articles/:id` | Update article | Admin/Editor |
| DELETE | `/api/v1/articles/:id` | Delete article | Admin |
| GET | `/api/v1/articles/category/:slug` | Get articles by category | Public |
| GET | `/api/v1/articles/search` | Search articles | Public |

### Users
| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| GET | `/api/v1/users` | Get all users | Admin |
| GET | `/api/v1/users/:id` | Get single user | Admin |
| PUT | `/api/v1/users/:id` | Update user | Admin/Owner |
| DELETE | `/api/v1/users/:id` | Delete user | Admin |
| GET | `/api/v1/users/profile` | Get user profile | Private |
| PUT | `/api/v1/users/profile` | Update own profile | Private |

### Media
| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| POST | `/api/v1/media/upload` | Upload image/video | Admin/Editor |
| GET | `/api/v1/media` | Get all media | Admin/Editor |
| GET | `/api/v1/media/:id` | Get single media | Admin/Editor |
| DELETE | `/api/v1/media/:id` | Delete media | Admin |

### Admin Dashboard
| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| GET | `/api/v1/admin/stats` | Get dashboard statistics | Admin |
| GET | `/api/v1/admin/users` | Manage users | Admin |
| GET | `/api/v1/admin/articles/pending` | Get pending articles | Admin |
| PUT | `/api/v1/admin/articles/:id/publish` | Publish article | Admin |
| GET | `/api/v1/admin/logs` | Get system logs | Admin |

## 📊 Request/Response Examples

### Create Article
```http
POST /api/v1/articles
Authorization: Bearer YOUR_JWT_TOKEN
Content-Type: application/json

{
  "title": "Breaking News: Technology Advancement",
  "content": "Article content here...",
  "summary": "Brief summary of the article",
  "category": "Technology",
  "tags": ["tech", "innovation", "ai"],
  "featuredImage": "image_id_from_media_upload",
  "status": "published",
  "author": "user_id"
}

Response:
{
  "success": true,
  "data": {
    "_id": "article_id",
    "title": "Breaking News: Technology Advancement",
    "slug": "breaking-news-technology-advancement",
    "content": "Article content here...",
    "category": {...},
    "createdAt": "2024-02-18T10:00:00.000Z"
  }
}
```

### Upload Media
```http
POST /api/v1/media/upload
Authorization: Bearer YOUR_JWT_TOKEN
Content-Type: multipart/form-data

file: [binary file data]
title: "News Image"
description: "Image description"

Response:
{
  "success": true,
  "data": {
    "_id": "media_id",
    "url": "https://cdn.primeworldmedia.com/uploads/image.jpg",
    "thumbnailUrl": "https://cdn.primeworldmedia.com/uploads/image-thumb.jpg",
    "type": "image",
    "size": 245678,
    "uploadedBy": "user_id"
  }
}
```

## 🔒 User Roles & Permissions

| Role | Permissions |
|------|-------------|
| **User** | View articles, manage own profile, save articles |
| **Editor** | All User permissions + Create/edit articles, upload media |
| **Admin** | All permissions + User management, publish articles, delete content, access admin dashboard |

## 📧 Email Templates

The system sends emails for:
- Welcome email (new registration)
- Email verification
- Password reset
- Article published notification
- Comment notifications
- Newsletter subscriptions

## 🗄️ Database Schema

### User Model
```javascript
{
  name: String,
  email: String (unique),
  password: String (hashed),
  role: String (enum: ['user', 'editor', 'admin']),
  avatar: String,
  isEmailVerified: Boolean,
  createdAt: Date,
  updatedAt: Date
}
```

### Article Model
```javascript
{
  title: String,
  slug: String (unique),
  content: String,
  summary: String,
  featuredImage: ObjectId (ref: Media),
  category: ObjectId (ref: Category),
  tags: [ObjectId] (ref: Tag),
  author: ObjectId (ref: User),
  status: String (enum: ['draft', 'published', 'archived']),
  views: Number,
  publishedAt: Date,
  createdAt: Date,
  updatedAt: Date
}
```

## 🧪 Testing

Run the complete test suite:
```bash
npm test
```

Test specific endpoints:
```bash
npm test -- auth.test.js
```

Generate coverage report:
```bash
npm run test:coverage
```

## 🚀 Deployment

### Environment Setup
1. Set `NODE_ENV=production`
2. Use strong JWT secrets
3. Configure production MongoDB
4. Set up AWS S3 or Cloudinary for media
5. Configure production email service
6. Build TypeScript files (`npm run build`)

### Manual Deployment

```bash
# Build TypeScript
npm run build

# Start production server
npm start
```

### Docker Deployment

Create a `Dockerfile`:
```dockerfile
FROM node:18-alpine

WORKDIR /app

# Copy package files
COPY package*.json ./
COPY tsconfig.json ./

# Install all dependencies (including devDependencies for build)
RUN npm ci

# Copy source code
COPY . .

# Build TypeScript
RUN npm run build

# Remove dev dependencies
RUN npm prune --production

EXPOSE 5000

# Run the compiled code
CMD ["node", "dist/index.js"]
```

Build and run:
```bash
docker build -t primeworldmedia-backend .
docker run -p 5000:5000 --env-file .env primeworldmedia-backend
```

### Using Docker Compose

```yaml
version: '3.8'
services:
  api:
    build: .
    ports:
      - "5000:5000"
    environment:
      - NODE_ENV=production
    depends_on:
      - mongodb
  
  mongodb:
    image: mongo:6
    volumes:
      - mongodb_data:/data/db
    ports:
      - "27017:27017"

volumes:
  mongodb_data:
```

### Production Checklist
- [ ] Enable HTTPS/SSL
- [ ] Set up proper CORS policies
- [ ] Configure rate limiting
- [ ] Set up monitoring (e.g., PM2, New Relic)
- [ ] Configure log rotation
- [ ] Set up automated backups for MongoDB
- [ ] Enable API documentation (Swagger)
- [ ] Configure CDN for media files
- [ ] Set up CI/CD pipeline

## 📈 Performance Optimization

- Database indexing on frequently queried fields
- Redis caching for frequently accessed data
- Image compression and CDN delivery
- API response pagination
- Query optimization with Mongoose
- Gzip compression for API responses

## 🔧 Configuration

### CORS Configuration
```javascript
// In app.js
const corsOptions = {
  origin: process.env.CLIENT_URL,
  credentials: true,
  optionsSuccessStatus: 200
};
app.use(cors(corsOptions));
```

### Rate Limiting
```javascript
// In middleware
const rateLimit = require('express-rate-limit');

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100 // limit each IP to 100 requests per windowMs
});
```

### TypeScript Configuration
The project uses TypeScript for type safety and better development experience.

**tsconfig.json** example:
```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "lib": ["ES2020"],
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

## 🤝 Contributing

We welcome contributions! Please follow these guidelines:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Write tests for new features
4. Ensure all tests pass (`npm test`)
5. Follow ESLint rules
6. Commit your changes (`git commit -m 'Add amazing feature'`)
7. Push to the branch (`git push origin feature/amazing-feature`)
8. Open a Pull Request

### Code Style
- Use ES6+ features
- Follow Airbnb JavaScript Style Guide
- Write meaningful variable and function names
- Add JSDoc comments for functions
- Keep functions small and focused

## 📝 API Documentation

Full API documentation is available at:
- **Swagger UI:** `http://localhost:5000/api-docs`
- **Postman Collection:** [Download here](link-to-postman-collection)

## 🐛 Error Handling

The API uses consistent error responses:
```json
{
  "success": false,
  "error": "Error message here",
  "statusCode": 400
}
```

Common HTTP Status Codes:
- `200` - Success
- `201` - Created
- `400` - Bad Request
- `401` - Unauthorized
- `403` - Forbidden
- `404` - Not Found
- `500` - Server Error

## 📞 Support

For support and questions:
- **Email:** dev@primeworldmedia.com
- **Documentation:** [API Docs](https://api-docs.primeworldmedia.com)
- **Issues:** [GitHub Issues](https://github.com/your-org/primeworldmedia-backend/issues)

## 👥 Team

- **Backend Team Lead** - [Name]
- **Senior Developers** - [Names]
- **DevOps Engineer** - [Name]

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🗺️ Roadmap

- [ ] Implement GraphQL API
- [ ] Add WebSocket support for real-time features
- [ ] Implement advanced caching with Redis
- [ ] Add Elasticsearch for better search
- [ ] Implement API versioning
- [ ] Add support for multiple languages
- [ ] Implement automated testing in CI/CD
- [ ] Add API analytics and monitoring

---

**Built with ❤️ by the Prime World Media Backend Team**
