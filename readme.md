# Telegram Bot

A Telegram bot for managing attack requests with admin approval system, MongoDB database, and external API integration.

## Features

- 🔐 User approval system with expiration dates
- 👑 Admin commands for user management
- 📊 Attack statistics and logging
- 🚫 Blocked ports validation
- 💾 MongoDB database for persistent storage
- 🔄 24/7 deployment ready (Railway, Heroku, etc.)

## Prerequisites

- Python 3.11 or higher
- MongoDB database (Atlas or local)
- Telegram Bot Token (from @BotFather)
- External API endpoint with authentication key

## Environment Variables Setup

Create a `.env` file in the root directory with the following variables:

```env
BOT_TOKEN=8700037699:AAFXursuSggbqA2QmNFHL_dSL-7QMe8REBs
MONGODB_URI=mongodb+srv://bgmi377258_db_user:1Kus6I4IJTA8HJfV@cluster0.6zsuxei.mongodb.net/?appName=Cluster0
your_mongodb_connection_string
DATABASE_NAME=my_database
API_URL=https://ip-lookup-check.p.rapidapi.com/?ip=138.199.3.1
API_KEY=474deedacamshca5f3371895796cp12c8ddjsn620714eb84a6
ADMIN_IDS=6207079474
```