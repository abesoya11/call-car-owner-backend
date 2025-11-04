# Node.js Authentication Backend

A simple Node.js backend with user authentication (signup and login) using Express, JWT, bcrypt, and MongoDB.

## Features

- ✅ User signup with password hashing (bcrypt)
- ✅ User login with JWT token generation
- ✅ Protected routes with JWT authentication middleware
- ✅ MongoDB database with Mongoose ODM
- ✅ Input validation with Mongoose schemas
- ✅ Password validation
- ✅ CORS enabled

## Project Structure

```
DummyBackend/
├── server.js              # Main application entry point
├── config/
│   └── database.js       # MongoDB connection configuration
├── routes/
│   └── auth.js           # Authentication routes (signup, login, profile)
├── models/
│   └── User.js           # Mongoose User model
├── middleware/
│   └── auth.js           # JWT authentication middleware
├── .env                  # Environment variables
├── .gitignore           # Git ignore file
└── package.json         # Project dependencies
```

## Setup Instructions

### 1. Install Dependencies

```bash
npm install
```

### 2. Set Up MongoDB

You have two options:

**Option A: Local MongoDB**

- Install MongoDB locally: https://www.mongodb.com/docs/manual/installation/
- Start MongoDB service:

  ```bash
  # macOS
  brew services start mongodb-community

  # Linux
  sudo systemctl start mongod
  ```

**Option B: MongoDB Atlas (Cloud)**

- Create a free account at https://www.mongodb.com/cloud/atlas
- Create a cluster and get your connection string
- Replace the connection string in `.env` file

### 3. Configure Environment Variables

The `.env` file contains:

```
PORT=3000
JWT_SECRET=your_super_secret_jwt_key_change_this_in_production
MONGODB_URI=mongodb://localhost:27017/dummybackend
```

**Important:**

- Change the `JWT_SECRET` to a strong random string in production
- Update `MONGODB_URI` with your MongoDB connection string
- For MongoDB Atlas: `mongodb+srv://username:password@cluster.mongodb.net/dummybackend`

Generate a secure JWT secret:

```bash
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
```

### 4. Start the Server

**Development mode (with auto-restart):**

```bash
npm run dev
```

**Production mode:**

```bash
npm start
```

The server will start on `http://localhost:3000`

## API Endpoints

### 1. Health Check

```
GET /
```

**Response:**

```json
{
  "message": "Authentication API is running"
}
```

### 2. Signup

```
POST /api/auth/signup
```

**Request Body:**

```json
{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "password123"
}
```

**Response (201):**

```json
{
  "message": "User created successfully",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": 1,
    "username": "john_doe",
    "email": "john@example.com"
  }
}
```

### 3. Login

```
POST /api/auth/login
```

**Request Body:**

```json
{
  "email": "john@example.com",
  "password": "password123"
}
```

**Response (200):**

```json
{
  "message": "Login successful",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": 1,
    "username": "john_doe",
    "email": "john@example.com"
  }
}
```

### 4. Get Profile (Protected Route)

```
GET /api/auth/profile
```

**Headers:**

```
Authorization: Bearer <your_jwt_token>
```

**Response (200):**

```json
{
  "user": {
    "id": 1,
    "username": "john_doe",
    "email": "john@example.com"
  }
}
```

## Testing with cURL

### Signup:

```bash
curl -X POST http://localhost:3000/api/auth/signup \
  -H "Content-Type: application/json" \
  -d '{"username":"john_doe","email":"john@example.com","password":"password123"}'
```

### Login:

```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"john@example.com","password":"password123"}'
```

### Get Profile (replace TOKEN with actual token):

```bash
curl -X GET http://localhost:3000/api/auth/profile \
  -H "Authorization: Bearer TOKEN"
```

## Testing with Postman

1. **Signup**: POST `http://localhost:3000/api/auth/signup` with JSON body
2. **Login**: POST `http://localhost:3000/api/auth/login` with JSON body
3. **Profile**: GET `http://localhost:3000/api/auth/profile` with Bearer token in Authorization header

## Security Notes

⚠️ **Important for Production:**

1. **Change JWT_SECRET**: Use a strong, randomly generated secret
2. **Use a Database**: Replace in-memory storage with MongoDB, PostgreSQL, etc.
3. **HTTPS**: Always use HTTPS in production
4. **Rate Limiting**: Add rate limiting to prevent brute force attacks
5. **Input Validation**: Add more robust validation (consider using libraries like `joi` or `express-validator`)
6. **Environment Variables**: Never commit `.env` file to version control

## Next Steps

To enhance this backend, consider adding:

- Database integration (MongoDB, PostgreSQL, MySQL)
- Email verification
- Password reset functionality
- Refresh tokens
- User profile updates
- Input validation with express-validator
- Rate limiting with express-rate-limit
- Logging with winston or morgan
- API documentation with Swagger

## License

ISC
