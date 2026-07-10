# PayPlus Backend API

Node.js/Express backend server for PayPlus payment platform.

## Features

- User authentication (Register/Login with JWT)
- Store management with API keys
- Transaction history tracking
- Withdrawal functionality
- Transfer functionality
- SQLite database

## Installation

```bash
npm install
```

## Environment Variables

Create a `.env` file based on `.env.example`:

```
PORT=5000
NODE_ENV=development
JWT_SECRET=your_jwt_secret_key_here
DB_PATH=./database.db
API_KEY_PREFIX=pk_
SECRET_KEY_PREFIX=sk_
```

## Running the Server

### Development (with auto-reload)
```bash
npm run dev
```

### Production
```bash
npm start
```

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user

### Store Management
- `POST /api/store/setup` - Setup store with API keys
- `GET /api/store/info` - Get store information

### Transactions
- `GET /api/transactions` - Get transaction history
- `POST /api/transactions/withdraw` - Withdraw money
- `POST /api/transactions/transfer` - Transfer money to another store

## Database Schema

### users
- id (PK)
- email (UNIQUE)
- password
- created_at

### stores
- id (PK)
- user_id (FK)
- store_name
- api_key
- secret_key
- balance
- created_at

### transactions
- id (PK)
- store_id (FK)
- type (withdraw, transfer_out, transfer_in)
- amount
- description
- status
- created_at

## Authentication

Two authentication methods:

1. **JWT Token** (User Authentication)
   - Header: `Authorization: Bearer {token}`

2. **API Key** (Store Authentication)
   - Header: `X-API-Key: {api_key}`
   - Header: `X-Secret-Key: {secret_key}`

## License

ISC
