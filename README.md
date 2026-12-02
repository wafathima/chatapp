# 💬 EnChat – Real-Time Chat Application

A modern real-time messaging application built to provide seamless and interactive communication. EnChat focuses on secure conversations, real-time message delivery, and an enhanced user experience with additional privacy features.

## ✨ Features

- 🔐 Secure user authentication
- 💬 Real-time messaging using Socket.IO
- 👥 Private and group conversations
- 🔒 Secret PIN-based chat hiding
- 📦 Archive conversations
- 🗑️ Delete conversations
- 😊 Emoji and sticker interactions
- ⚡ Instant message updates

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Next.js | Frontend |
| TypeScript | Type safety |
| Node.js | Backend runtime |
| Express.js | REST API |
| Socket.IO | Real-time communication |
| PostgreSQL | Database |

## 📂 Project Structure

```text
EnChat/
├── frontend/
│   ├── src/
│   └── public/
├── backend/
│   ├── src/
│   └── package.json
└── README.md
```

## ⚙️ Installation & Setup

**1. Clone the repository**

```bash
git clone YOUR_REPOSITORY_URL
cd EnChat
```

**2. Install dependencies**

Install frontend and backend dependencies separately:

```bash
cd frontend
npm install

cd ../backend
npm install
```

**3. Configure environment variables**

Create `.env` files in the frontend and backend directories.

Backend example:

```env
PORT=5000
DATABASE_URL=your_postgresql_url
JWT_SECRET=your_secret_key
CLIENT_URL=http://localhost:3000
```

Frontend example:

```env
NEXT_PUBLIC_API_URL=http://localhost:5000
```

**4. Start the backend**

```bash
cd backend
npm run dev
```

**5. Start the frontend**

```bash
cd frontend
npm run dev
```

Open `http://localhost:3000` in your browser.

## 🔮 Future Improvements

- Message read receipts
- Voice and video calling
- File and media sharing
- Push notifications
- Enhanced end-to-end encryption

## 👩‍💻 Developer

**Wafa Fathima**

Full Stack Developer

⭐ If you find this project interesting, consider giving it a star!
