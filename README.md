# 🐝 DoubtHive – A Gamified Doubt Resolution Platform

**Learn Together. Solve Together. Grow Together.**

## 📌 About the Project

DoubtHive is a gamified doubt resolution platform designed to create an interactive learning environment for students and faculty.

It allows students to post academic doubts, receive answers from peers and faculty, and share knowledge. Faculty members can provide answers and learning resources, while students earn experience points (XP), badges, and rewards for their contributions.

The platform encourages collaborative learning through gamification, making the process of asking and resolving doubts more engaging.

## 🎯 Objectives

- Provide a centralized platform for academic doubt resolution.
- Encourage peer-to-peer learning and collaboration.
- Connect students with faculty members.
- Motivate students through rewards and gamification.
- Build an interactive and engaging learning community.

## ✨ Key Features

### 👨‍🎓 Student Module
- Register and log in securely.
- Post academic doubts.
- View and search existing doubts.
- Answer other students' questions.
- Upvote and downvote answers.
- Accept the most helpful answers.
- Earn XP and badges.
- View leaderboard rankings.
- Redeem rewards using earned XP.

### 👩‍🏫 Faculty Module
- View student doubts.
- Provide expert answers.
- Share educational resources and videos.
- Support students in resolving academic questions.

### 🛡️ Admin Module
- Manage platform activities.
- Monitor users and discussions.
- Manage the platform and its resources.

### 🎮 Gamification
- XP and reputation points.
- Badges and achievements.
- Leaderboard rankings.
- Rewards and redemption system.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend |
| Vite | Development and build tool |
| Node.js | Backend runtime |
| Express.js | Backend framework |
| MongoDB | Database |
| JWT | Authentication |
| CSS | User interface |

## 📂 Project Structure

```text
DoubtHive/
│
├── client/
│   ├── src/
│   │   ├── api/
│   │   ├── components/
│   │   ├── constants/
│   │   ├── context/
│   │   ├── pages/
│   │   └── utils/
│   └── package.json
│
├── server/
│   ├── routes/
│   ├── controllers/
│   ├── models/
│   ├── middleware/
│   └── package.json
│
├── .gitignore
└── README.md
```

*Note: The backend folder structure above is illustrative; adjust it to match your actual files.*

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/DoubtHive.git
cd DoubtHive
```

### 2. Install Frontend Dependencies

```bash
cd client
npm install
```

### 3. Install Backend Dependencies

Open another terminal:

```bash
cd server
npm install
```

### 4. Configure Environment Variables

Create a `.env` file inside the server folder.

Configure your MongoDB connection string, JWT secret, and other required environment variables according to your server configuration.

**Never upload your actual `.env` file or secret keys to GitHub.**

### 5. Run the Backend

```bash
cd server
npm run dev
```

### 6. Run the Frontend

```bash
cd client
npm run dev
```

Open the local URL displayed by Vite in your browser.

## 🚀 Future Enhancements

- AI-powered doubt recommendations.
- Real-time doubt notifications.
- Advanced analytics for student learning progress.
- More interactive learning resources.
- Enhanced mobile responsiveness.

## 👩‍💻 Developed By

**Shaliha U**

**Sherly Priya S**

Computer Science and Engineering

## 🎓 Project Type

College Mini Project

## ❤️ Acknowledgement

Developed with the aim of making academic learning more collaborative, accessible, and engaging.

**DoubtHive – Every Doubt Deserves an Answer! 🐝**
