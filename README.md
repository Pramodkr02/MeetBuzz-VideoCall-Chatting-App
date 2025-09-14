<h1 align="center">✨ Slack Clone with Chat & Video Calling ✨</h1>



Highlights:

- 💬 Real-time Messaging with Threads, Reactions & Pinned Messages
- 📂 File Sharing (Images, PDFs, ZIPs & more)
- 📊 Polls with Multiple Options, Anonymous Mode, Suggestions & Comments
- 🔐 Clerk Authentication with Secure User Management
- 📨 Direct Messages & Private Channels
- 📹 1-on-1 and Group Video Calls with Screen Sharing & Recording
- 🎉 Real-time Reactions during Calls
- 🔧 Background Jobs powered by Inngest
- 🚨 Production-grade Error Monitoring with Sentry
- 🤖 AI-powered Code Suggestions with CodeRabbit
- 🚀 Free Deployment Setup
- 🎯 Built with Scalable Technologies like Stream
- ⏳ And much more!

---

## 🧪 .env Setup

### Backend (`/backend`)

```
PORT=3000
MONGO_URI=mongodb+srv://pramodkr02info_db_user:VXw2CkU2XSfqN4w2@cluster0.mkazfax.mongodb.net/BuzzMeet_db?retryWrites=true&w=majority&appName=Cluster0

NODE_ENV=development

CLERK_PUBLISHABLE_KEY=pk_test_bWF0dXJlLXJvdWdoeS0xNy5jbGVyay5hY2NvdW50cy5kZXYk
CLERK_SECRET_KEY=sk_test_evmmFbb9TE7ABP0snuDABSIDJO4yMhANpIMQtVYTzp

STREAM_API_KEY=fvhbdwszm8yg
STREAM_API_SECRET=dwqgtrbakvwy953rmjwqzaxtgbm73q5wgasgmbcafrf5wztubkfvugg475wftg3b

SENTRY_DSN=https://f848cee2d656fc9e4b66bf3c543702f4@o4510018226159616.ingest.us.sentry.io/4510018240774144

INNGEST_EVENT_KEY=iYy29uDnaUlr933aVaXdYnsOWDVtowXm9lO81DuYS32Nyinf1iv294ZjgqxuC5N6ioLaXFZ8289lUQnXc_J8yg
INNGEST_SIGNING_KEY=signkey-prod-142d806597a5efd68473bfbd70da69535b7a8672dd3016e74fc014f77935591c


```

### Frontend (`/frontend`)

```
VITE_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key_here
VITE_STREAM_API_KEY=your_stream_api_key_here
VITE_SENTRY_DSN=your_sentry_dsn_here
VITE_API_BASE_URL=http://localhost:5001/api
```

---

## 🔧 Run the Backend

```bash
cd backend
npm install
npm run dev
```

## 💻 Run the Frontend

```bash
cd frontend
npm install
npm run dev
```
