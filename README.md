# BioGenAI - AI-Powered Biotechnology Learning Platform

An intelligent learning platform that uses Google Gemini AI to provide personalized biotechnology education with adaptive learning, smart assessments, and real-time progress tracking.

## Features

- 🤖 **AI-Powered Chatbot**: Integrated with Google Gemini API for intelligent, context-aware responses
- 📊 **Learning Analytics**: Track progress, XP, and mastery across modules
- 🧬 **Biotechnology Focus**: Specialized in genetic engineering, CRISPR, cell biology, and more
- 💾 **Database Integration**: MongoDB for persistent storage of chat history, user progress, and quiz results
- 🎯 **Adaptive Learning**: AI-generated content that adapts to your learning pace

## Tech Stack

- **Frontend**: HTML, CSS, JavaScript (Vanilla)
- **Backend**: Node.js, Express.js
- **AI**: Google Gemini API
- **Database**: MongoDB

## Prerequisites

- Node.js (v18 or higher)
- MongoDB (local installation or MongoDB Atlas account)
- Google Gemini API key ([Get one here](https://makersuite.google.com/app/apikey))

## Setup Instructions

### 1. Install Dependencies

```bash
cd server
npm install
```

### 2. Configure Environment Variables

Copy the example environment file and add your credentials:

```bash
cp .env.example .env
```

Edit `.env` and add your credentials:

```env
GEMINI_API_KEY=your_gemini_api_key_here
MONGODB_URI=mongodb://localhost:27017/biogenai
PORT=3000
```

**For MongoDB Atlas (Cloud):**
```env
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/biogenai
```

### 3. Initialize Database

Run the database initialization script to create indexes:

```bash
node db-init.js
```

### 4. Start the Server

```bash
npm start
```

For development with auto-reload:
```bash
npm run dev
```

The server will start on `http://localhost:3000`

### 5. Open the Frontend

Open `index.html` in your browser or use a local server:

```bash
# Using Python
python -m http.server 8000

# Using Node.js http-server
npx http-server -p 8000
```

Then navigate to `http://localhost:8000`

## API Endpoints

### Chat
- `POST /api/chat` - Send a message to the AI tutor
- `GET /api/chat/history/:userId` - Get chat history for a user
- `DELETE /api/chat/history/:userId` - Clear chat history

### User Progress
- `GET /api/user/:userId/progress` - Get user learning progress
- `POST /api/user/:userId/progress` - Update user progress

### Quiz Results
- `POST /api/quiz/results` - Save quiz results and update XP

## Database Schema

### Collections

**chat_history**
```javascript
{
  userId: String,
  role: String, // 'user' or 'model'
  text: String,
  timestamp: Date
}
```

**users**
```javascript
{
  userId: String (unique),
  totalXP: Number,
  progress: Object, // { moduleName: progressPercentage }
  createdAt: Date,
  lastUpdated: Date
}
```

**quiz_results**
```javascript
{
  userId: String,
  module: String,
  score: Number,
  totalQuestions: Number,
  answers: Array,
  timestamp: Date
}
```

## Project Structure

```
daredevils/
├── server/
│   ├── server.js          # Express server with Gemini API
│   ├── db-init.js         # Database initialization
│   ├── package.json       # Node.js dependencies
│   └── .env.example       # Environment variables template
├── js/
│   ├── main.js            # Frontend chat integration
│   ├── dashboard.js       # Dashboard functionality
│   └── ...
├── styles/
│   └── main.css           # Styling
├── index.html             # Landing page
├── dashboard.html         # Main dashboard
└── README.md              # This file
```

## Configuration

### Changing API URL

If your backend runs on a different port or domain, update the API URL in `js/main.js`:

```javascript
const API_BASE_URL = 'http://localhost:3000/api';
```

### Gemini Model

To use a different Gemini model, edit `server/server.js`:

```javascript
const model = genAI.getGenerativeModel({ model: 'gemini-pro' });
// Options: 'gemini-pro', 'gemini-pro-vision', etc.
```

## Troubleshooting

### Server won't start
- Check if MongoDB is running (if using local MongoDB)
- Verify your `.env` file has correct credentials
- Ensure port 3000 is not already in use

### Chat not working
- Verify the server is running on `http://localhost:3000`
- Check browser console for CORS errors
- Ensure GEMINI_API_KEY is set correctly

### Database connection issues
- Verify MongoDB URI is correct
- Check MongoDB is accessible (firewall, network)
- For Atlas, ensure your IP is whitelisted

## Security Notes

- Never commit `.env` file to version control
- Keep your Gemini API key secure
- Use environment variables for all sensitive data
- Consider adding authentication for production use

## License

MIT

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
