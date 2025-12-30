# Microservices Chat Application

A real-time chat application built with microservices architecture using Node.js, TypeScript, Socket.io, RabbitMQ, MongoDB, Nginx, and Docker.

## Architecture

This application consists of the following microservices:

1. **User Service** (Port 8081) - Handles user registration and authentication
2. **Chat Service** (Port 8082) - Manages real-time messaging with Socket.io
3. **Notification Service** (Port 8083) - Sends email and push notifications
4. **API Gateway** (Port 8080) - Routes requests to appropriate microservices
5. **Nginx** (Port 85) - Reverse proxy for production deployment

## Prerequisites

Before you begin, ensure you have the following installed:

- Node.js (v18 or higher) and npm
- TypeScript (install globally: `npm install -g typescript`)
- Docker and Docker Compose
- MongoDB (local or cloud instance)
- RabbitMQ account (CloudAMQP recommended)

## Setup Instructions

### 1. Environment Variables

Each service requires a `.env` file. Create `.env` files in the following directories:

#### User Service (`chat-server/user-service/.env`)
```env
NODE_ENV="development"
PORT=8081
JWT_SECRET="your-secret-key-here"
MONGO_URI="mongodb://localhost:27017/chat-app"
MESSAGE_BROKER_URL="amqp://your-rabbitmq-url"
```

#### Chat Service (`chat-server/chat-service/.env`)
```env
NODE_ENV="development"
PORT=8082
JWT_SECRET="your-secret-key-here"
MONGO_URI="mongodb://localhost:27017/chat-app"
MESSAGE_BROKER_URL="amqp://your-rabbitmq-url"
```

#### Notification Service (`chat-server/notification-service/.env`)
```env
NODE_ENV="development"
PORT=8083
MESSAGE_BROKER_URL="amqp://your-rabbitmq-url"
SMTP_HOST="smtp-relay.brevo.com"
SMTP_PORT=587
SMTP_USER="your-sendinblue-email"
SMTP_PASS="your-sendinblue-password"
SENDINBLUE_APIKEY="your-sendinblue-api-key"
EMAIL_FROM="your-email@example.com"
```

### 2. RabbitMQ Setup

1. Visit [CloudAMQP](https://www.cloudamqp.com/) and create a free account
2. Create a new instance
3. Copy the AMQP URL from your instance details
4. Replace `{{YOUR_MESSAGE_BROKER_URL}}` in all `.env` files with your RabbitMQ URL

### 3. MongoDB Setup

- Use MongoDB locally or create a cloud cluster at [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
- Update `MONGO_URI` in your `.env` files with your MongoDB connection string

### 4. Email Service Setup (SendInBlue/Brevo)

1. Visit [Brevo](https://www.brevo.com/) and create an account
2. Navigate to SMTP & API section
3. Create an SMTP key and copy the password
4. Create an API key
5. Update the notification service `.env` file with your credentials

### 5. Install Dependencies

Navigate to each service directory and install dependencies:

```bash
# User Service
cd user-service
npm install

# Chat Service
cd ../chat-service
npm install

# Notification Service
cd ../notification-service
npm install

# Gateway
cd ../gateway
npm install
```

## Running the Application

### Development Mode (Individual Services)

Start each service separately:

```bash
# Terminal 1 - User Service
cd user-service
npm run dev

# Terminal 2 - Chat Service
cd chat-service
npm run dev

# Terminal 3 - Notification Service
cd notification-service
npm run dev

# Terminal 4 - Gateway
cd gateway
npm run dev
```

### Production Mode (Docker)

Build and run all services using Docker Compose:

```bash
# From the chat-server root directory
docker-compose up --build
```

This will start:
- MongoDB container
- User Service (port 8081)
- Chat Service (port 8082)
- Notification Service (port 8083)
- Nginx reverse proxy (port 85)

## API Endpoints

### User Service

- `POST /register` - Register a new user
  ```json
  {
    "name": "John Doe",
    "email": "john@example.com",
    "password": "password123"
  }
  ```

- `POST /login` - Login user
  ```json
  {
    "email": "john@example.com",
    "password": "password123"
  }
  ```

### Chat Service

- `POST /send` - Send a message (requires Authorization header with JWT token)
  ```json
  {
    "receiverId": "user-id-here",
    "message": "Hello there!"
  }
  ```

- `GET /get/:receiverId` - Get conversation with a user (requires Authorization header)

### API Gateway Routes

- `/api/auth/*` - Routes to User Service
- `/api/messages/*` - Routes to Chat Service
- `/api/notifications/*` - Routes to Notification Service

## Testing

Use Postman or any API testing tool to test the endpoints:

1. Register a user: `POST http://localhost:8080/api/auth/register`
2. Login: `POST http://localhost:8080/api/auth/login`
3. Send a message: `POST http://localhost:8080/api/messages/send` (include JWT token in Authorization header)
4. Get conversation: `GET http://localhost:8080/api/messages/get/:receiverId`

## Project Structure

```
chat-server/
├── user-service/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── database/
│   │   ├── middleware/
│   │   ├── routes/
│   │   ├── services/
│   │   ├── utils/
│   │   └── server.ts
│   ├── Dockerfile
│   └── package.json
├── chat-service/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── database/
│   │   ├── middleware/
│   │   ├── routes/
│   │   ├── services/
│   │   ├── utils/
│   │   ├── app.ts
│   │   └── server.ts
│   ├── Dockerfile
│   └── package.json
├── notification-service/
│   ├── src/
│   │   ├── config/
│   │   ├── middleware/
│   │   ├── services/
│   │   ├── utils/
│   │   └── server.ts
│   ├── Dockerfile
│   └── package.json
├── gateway/
│   ├── index.ts
│   └── package.json
├── nginx/
│   ├── Dockerfile
│   └── nginx.conf
├── docker-compose.yml
└── .gitignore
```

## Notes

- Make sure all services use the same `JWT_SECRET` for token validation
- The Chat Service uses Socket.io for real-time communication
- Notifications are sent via email when users are offline
- All services communicate through RabbitMQ message queues
- MongoDB is used as the primary database for all services

## Troubleshooting

1. **Port conflicts**: Ensure ports 8080, 8081, 8082, 8083, and 85 are available
2. **MongoDB connection**: Verify your MongoDB URI is correct and accessible
3. **RabbitMQ connection**: Check your RabbitMQ URL and ensure the service is running
4. **TypeScript errors**: Run `npm install` in each service directory to ensure all types are installed

## License

ISC

