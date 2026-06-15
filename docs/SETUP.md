# CA Firm Website - Setup Guide

## Prerequisites

- **Node.js**: v18.0.0 or higher
- **npm** or **yarn**: Latest version
- **MongoDB**: v6.0 or higher (local or MongoDB Atlas)
- **Git**: For version control
- **VS Code** or any code editor

## Installation Steps

### 1. Clone the Repository

```bash
git clone https://github.com/rajendragadgilco-wq/CA-Firm-Website.git
cd CA-Firm-Website
```

### 2. Install Root Dependencies

```bash
npm install
```

### 3. Setup Environment Variables

```bash
cp .env.example .env.local
```

Edit `.env.local` with your configuration:

```env
# MongoDB
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/ca-firm

# JWT
JWT_SECRET=your_super_secret_key_change_this

# Email (Gmail example)
EMAIL_USER=your_email@gmail.com
EMAIL_PASSWORD=your_app_password

# Twilio (WhatsApp)
TWILIO_ACCOUNT_SID=your_account_sid
TWILIO_AUTH_TOKEN=your_auth_token

# Google Maps
NEXT_PUBLIC_GOOGLE_MAPS_API_KEY=your_api_key
```

### 4. Frontend Setup

```bash
cd frontend
npm install
cd ..
```

### 5. Backend Setup

```bash
cd backend
npm install
cd ..
```

### 6. Database Setup

#### Option A: MongoDB Atlas (Recommended)

1. Go to [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Create a free account
3. Create a new cluster
4. Create a database user
5. Get connection string
6. Add to `.env.local`

#### Option B: Local MongoDB

```bash
# Windows (with Chocolatey)
choco install mongodb-community

# macOS (with Homebrew)
brew tap mongodb/brew
brew install mongodb-community

# Linux (Ubuntu)
wget -qO - https://www.mongodb.org/static/pgp/server-6.0.asc | apt-key add -
echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu focal/mongodb-org/6.0 multiverse" | tee /etc/apt/sources.list.d/mongodb-org-6.0.list
apt-get update
apt-get install -y mongodb-org
sudo systemctl start mongod
```

### 7. Start Development Servers

```bash
npm run dev
```

This will start both frontend and backend simultaneously:
- **Frontend**: http://localhost:3000
- **Backend**: http://localhost:5000

## Docker Setup (Optional)

### Using Docker Compose

```bash
# Build and start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

This will start:
- MongoDB: localhost:27017
- Backend: localhost:5000
- Frontend: localhost:3000

## Configuration Details

### Email Setup (Gmail)

1. Enable 2-Step Verification in Google Account
2. Create App Password
3. Add to `.env.local`:
   ```env
   EMAIL_USER=your_email@gmail.com
   EMAIL_PASSWORD=your_16_character_app_password
   ```

### Twilio Setup (WhatsApp)

1. Sign up at [Twilio](https://www.twilio.com)
2. Get Account SID and Auth Token
3. Create WhatsApp Sender
4. Add to `.env.local`:
   ```env
   TWILIO_ACCOUNT_SID=your_sid
   TWILIO_AUTH_TOKEN=your_token
   TWILIO_WHATSAPP_NUMBER=whatsapp:+1234567890
   ```

### Google Maps API

1. Go to [Google Cloud Console](https://console.cloud.google.com)
2. Create a new project
3. Enable Maps JavaScript API
4. Create API Key
5. Add to `.env.local`:
   ```env
   NEXT_PUBLIC_GOOGLE_MAPS_API_KEY=your_api_key
   ```

### JWT Configuration

Change the JWT_SECRET to a strong random string:

```bash
# Generate a secure token
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

## Verify Installation

### Check Frontend

```bash
# Test API connection
curl http://localhost:3000/api/health
```

### Check Backend

```bash
# Test backend
curl http://localhost:5000/api/health
```

### Check Database

```bash
# Connect to MongoDB
mongo mongodb+srv://username:password@cluster.mongodb.net/ca-firm
```

## Common Issues & Solutions

### Port Already in Use

```bash
# Kill process on port 3000
npx kill-port 3000

# Kill process on port 5000
npx kill-port 5000
```

### MongoDB Connection Error

- Check MongoDB URI in `.env.local`
- Verify MongoDB is running
- Check network access in MongoDB Atlas
- Ensure firewall allows MongoDB port

### CORS Error

- Check `CORS_ORIGIN` in `.env.local`
- Ensure backend has correct CORS configuration
- Restart backend server

### Module Not Found

```bash
# Reinstall dependencies
rm -rf node_modules
npm install
```

## Next Steps

1. Read the [API Documentation](./API.md)
2. Review [Database Schema](./DATABASE.md)
3. Check [Deployment Guide](./DEPLOYMENT.md)
4. Explore the codebase
5. Start building features!

## Getting Help

- Check documentation in `/docs` folder
- Search GitHub issues
- Read error messages carefully
- Check console logs
- Contact support: info@abcassociates.com
