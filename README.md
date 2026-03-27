# EduReach College Intelligence Bot

A full-stack AI-powered platform built for EduReach College, Hyderabad. Students can chat with an AI counselor that pulls real answers from the college knowledge base, or request an instant callback from a voice-based AI assistant — no waiting on hold.

![Node.js](https://img.shields.io/badge/Node.js-22+-green)
![React](https://img.shields.io/badge/React-19-blue)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-brightgreen)
![Gemini](https://img.shields.io/badge/Gemini-2.0--flash-orange)

## What It Does

- **AI Chat Counselor** — Students type questions like "What's the fee for B.Tech CSE?" and get accurate answers sourced from the college database using RAG (Retrieval-Augmented Generation)
- **Voice Callback** — Students enter their phone number and an AI counselor calls them back within seconds via Vapi + Twilio
- **Secure Auth** — JWT-based signup/login with bcrypt password hashing
- **College Website** — Course listings, mentor profiles, placement stats, campus life — all in one place

## Tech Stack

| Layer | Tech |
|-------|------|
| Frontend | React 19, Tailwind CSS, Vite, React Router |
| Backend | Node.js 22+, Express 5, TypeScript |
| Database | MongoDB Atlas with Vector Search |
| AI/ML | Google Gemini 2.0 Flash, Gemini Embeddings, LangChain |
| Voice | Vapi AI, Twilio |
| Auth | JWT, bcrypt |

## Project Structure

```
EduReachCollegeChatBot/
├── client/                 # React frontend
│   ├── src/
│   │   ├── components/     # Navbar, ChatDrawer, CallPopup, etc.
│   │   ├── pages/          # HomePage, LoginPage, SignupPage
│   │   ├── services/       # API calls
│   │   └── context/        # Auth context
│   └── package.json
├── server/                 # Node.js backend
│   ├── src/
│   │   ├── controllers/    # Auth, Chat, Vapi handlers
│   │   ├── services/       # RAG pipeline, Vapi integration
│   │   ├── models/         # Mongoose schemas
│   │   ├── middleware/     # JWT auth, error handling
│   │   ├── routes/         # API route definitions
│   │   └── server.ts       # Entry point
│   └── knowledge-base/     # College data (.txt)
└── README.md
```

## How the RAG Pipeline Works

1. On startup, the server reads `edureach-knowledge.txt` and splits it into chunks
2. Each chunk gets embedded using Google's `gemini-embedding-001` (3072 dimensions)
3. Embeddings are stored in MongoDB Atlas `knowledge_docs` collection
4. When a student asks a question, the query is embedded and matched against stored vectors using Atlas Vector Search
5. Top 3 matching chunks are fed to Gemini 2.0 Flash as context
6. The model generates a grounded, accurate response

## Getting Started

### Prerequisites

- Node.js 22+
- MongoDB Atlas account with Vector Search enabled
- Google AI Studio API key
- Vapi account (optional, for voice calls)

### Setup

**Server:**
```bash
cd server
npm install
```

Create a `.env` file:
```
PORT=5000
NODE_ENV=development
MONGODB_URI=your_mongodb_atlas_uri
JWT_SECRET=your_secret_key
JWT_EXPIRES_IN=3d
CLIENT_URL=http://localhost:5173
GOOGLE_API_KEY=your_google_api_key
VAPI_API_KEY=your_vapi_key
VAPI_PHONE_NUMBER_ID=your_phone_id
VAPI_ASSISTANT_ID=your_assistant_id
```

```bash
npm run dev
```

**Client:**
```bash
cd client
npm install
npm run dev
```

### MongoDB Atlas Vector Search Index

Create a vector search index named `edureach_vector_index` on the `knowledge_docs` collection:

```json
{
  "fields": [
    {
      "numDimensions": 3072,
      "path": "embedding",
      "similarity": "cosine",
      "type": "vector"
    }
  ]
}
```

## API Endpoints

| Method | Route | Auth | Description |
|--------|-------|------|-------------|
| POST | `/api/auth/register` | Public | Create account |
| POST | `/api/auth/login` | Public | Login and get JWT |
| GET | `/api/auth/me` | Protected | Get user profile |
| POST | `/api/chat/message` | Public | Send message to AI chatbot |
| POST | `/api/vapi/call` | Protected | Request AI voice callback |

## Deployment

- **Server** → [Render](https://render.com) (free tier)
- **Client** → [Vercel](https://vercel.com) (free tier)
- **Database** → MongoDB Atlas (free M0 cluster)

## Author

**KAVVAM ARUNKUMAR REDDY**

## License

MIT
