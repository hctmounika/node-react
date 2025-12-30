# Quick Setup Guide

## Environment Variables Setup

You need to create `.env` files in each service directory. Here are the templates:

### 1. User Service (`user-service/.env`)

Create this file: `chat-server/user-service/.env`

```env
NODE_ENV="development"
PORT=8081
JWT_SECRET="your-secret-key-here-make-it-long-and-random"
MONGO_URI="mongodb://localhost:27017/chat-app"
MESSAGE_BROKER_URL="amqp://your-rabbitmq-url-here"
```

### 2. Chat Service (`chat-service/.env`)

Create this file: `chat-server/chat-service/.env`

```env
NODE_ENV="development"
PORT=8082
JWT_SECRET="your-secret-key-here-make-it-long-and-random"
MONGO_URI="mongodb://localhost:27017/chat-app"
MESSAGE_BROKER_URL="amqp://your-rabbitmq-url-here"
```

**Important**: Use the same `JWT_SECRET` as in User Service!

### 3. Notification Service (`notification-service/.env`)

Create this file: `chat-server/notification-service/.env`

```env
NODE_ENV="development"
PORT=8083
MESSAGE_BROKER_URL="amqp://your-rabbitmq-url-here"
SMTP_HOST="smtp-relay.brevo.com"
SMTP_PORT=587
SMTP_USER="your-sendinblue-email@example.com"
SMTP_PASS="your-sendinblue-smtp-password"
SENDINBLUE_APIKEY="your-sendinblue-api-key"
EMAIL_FROM="your-email@example.com"
```

## Getting Your Credentials

### RabbitMQ (CloudAMQP)
1. Go to https://www.cloudamqp.com/
2. Sign up for a free account
3. Create a new instance
4. Copy the AMQP URL from the instance details
5. Use this URL for `MESSAGE_BROKER_URL` in all services

### MongoDB
- **Local**: Use `mongodb://localhost:27017/chat-app`
- **Cloud (MongoDB Atlas)**: 
  1. Create a free cluster at https://www.mongodb.com/cloud/atlas
  2. Get your connection string
  3. Replace `<password>` with your database password
  4. Use this as your `MONGO_URI`

### SendInBlue/Brevo (Email Service)
1. Go to https://www.brevo.com/
2. Sign up for a free account
3. Navigate to **SMTP & API** section
4. Create an SMTP key and copy the password → Use for `SMTP_PASS`
5. Create an API key → Use for `SENDINBLUE_APIKEY`
6. Use your account email for `SMTP_USER`
7. Use your preferred email for `EMAIL_FROM`

## Quick Start Commands

After setting up all `.env` files:

```bash
# Install dependencies for all services
cd user-service && npm install && cd ..
cd chat-service && npm install && cd ..
cd notification-service && npm install && cd ..
cd gateway && npm install && cd ..

# Run in development (4 separate terminals)
# Terminal 1:
cd user-service && npm run dev

# Terminal 2:
cd chat-service && npm run dev

# Terminal 3:
cd notification-service && npm run dev

# Terminal 4:
cd gateway && npm run dev
```

Or use Docker:

```bash
# From chat-server root directory
docker-compose up --build
```

## Testing

1. Start all services
2. Register a user: `POST http://localhost:8080/api/auth/register`
3. Login: `POST http://localhost:8080/api/auth/login` (save the token)
4. Send a message: `POST http://localhost:8080/api/messages/send` with Authorization header: `Bearer <your-token>`

