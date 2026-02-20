# Quick Start Guide

Get BioGenAI up and running in 5 minutes!

## Prerequisites

- Node.js installed (v18+)
- MongoDB running locally OR MongoDB Atlas account
- Google Gemini API key ([Get one here](https://makersuite.google.com/app/apikey))

## Step-by-Step Setup

### 1. Install Backend Dependencies

```bash
cd server
npm install
```

### 2. Configure Environment

```bash
# Copy the example env file
cp .env.example .env

# Edit .env and add your credentials:
# - GEMINI_API_KEY=your_key_here
# - MONGODB_URI=mongodb://localhost:27017/biogenai
```

**For MongoDB Atlas (Cloud):**
```env
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/biogenai
```

### 3. Initialize Database

```bash
npm run db-init
```

### 4. Start the Server

```bash
npm start
```

You should see:
```
🚀 BioGenAI Server running on http://localhost:3000
📚 API endpoints available at http://localhost:3000/api
✅ Connected to MongoDB
```

### 5. Open the Frontend

Open `index.html` in your browser, or use a local server:

```bash
# From project root
python -m http.server 8000
# Then visit http://localhost:8000
```

### 6. Test the Chatbot

1. Click the 🤖 AI chat button
2. Ask a biotechnology question like "What is CRISPR-Cas9?"
3. You should get an AI-powered response!

## Troubleshooting

### "Cannot connect to server"
- Make sure the server is running (`npm start` in the `server` folder)
- Check that port 3000 is not in use
- Verify your `.env` file has correct values

### "MongoDB connection error"
- If using local MongoDB: Make sure MongoDB is running
- If using Atlas: Check your connection string and IP whitelist

### "Gemini API error"
- Verify your `GEMINI_API_KEY` in `.env` is correct
- Check your API key hasn't exceeded rate limits

## Next Steps

- Explore the learning modules
- Take quizzes to earn XP
- Check your progress in the analytics dashboard
- Customize the AI tutor's behavior in `server/server.js`

## Development Mode

For auto-reload during development:

```bash
npm run dev
```

The server will automatically restart when you make changes.
