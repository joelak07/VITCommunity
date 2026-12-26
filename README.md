# VIT Community

A student community platform for **VIT** students to share notes, find previous year question papers, post in a community feed and climb a contribution leaderboard. Sign-in is limited to official `@vitstudent.ac.in` Google accounts, so only verified students can use it.

**Live demo:** [vitcommunity.vercel.app](https://vitcommunity.vercel.app)

## Features

- **Google sign-in, students only:** authentication with Firebase Auth. Only `vitstudent.ac.in` email addresses are accepted.
- **Notes sharing:** browse notes by subject and upload files, which are stored in Firebase Storage.
- **Previous year question papers:** search and download past papers by course.
- **Community feed:** create posts and react with likes, dislikes and 🔥.
- **Profiles:** edit your own profile and view other students' profiles.
- **Leaderboard:** users earn points for contributing. The top 20 appear on the leaderboard and the top 3 on the home page.
- **Feedback:** send feedback to the maintainers.
- **Admin view:** moderation tools for admins.

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React 18, React Router 6 |
| Auth | Firebase Authentication (Google provider) |
| Database | Cloud Firestore (`users`, `posts`, `subjects`, `prevqp`, `feedback`, `admin`) |
| File storage | Firebase Storage |
| UI | Material UI icons, Font Awesome, React Icons, React Toastify |
| Hosting | Vercel / Firebase Hosting |

## Getting Started

### Prerequisites
- Node.js 16+ and npm
- A Firebase project with Authentication (Google), Firestore and Storage enabled

### Installation

```bash
git clone https://github.com/joelak07/VITCommunity.git
cd VITCommunity
npm install
```

Create a `.env` file in the project root with your Firebase config:

```env
REACT_APP_FIREBASE_API_KEY=your_api_key
REACT_APP_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
REACT_APP_FIREBASE_PROJECT_ID=your_project_id
REACT_APP_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
REACT_APP_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
REACT_APP_FIREBASE_APP_ID=your_app_id
REACT_APP_FIREBASE_MEASUREMENT_ID=your_measurement_id
```

Start the development server:

```bash
npm start
```

The app runs at [http://localhost:3000](http://localhost:3000).

### Deploy to Firebase Hosting

```bash
npm run build
firebase deploy
```

## Project Structure

```
src/
├── firebase.js           # Firebase initialisation
├── App.js                # Routes
└── Pages/
    ├── Login/, SignUp/   # Google auth + onboarding
    ├── Home/             # Dashboard + admin view
    ├── Notes/            # Subject list, notes viewer, uploads
    ├── PreviousQP/       # Question paper search and viewer
    ├── Community/        # Feed, posts, profiles
    ├── Leaderboard/      # Points ranking
    ├── Feedback/
    └── Navbar/, Footer.jsx
```

## License

Licensed under the [Apache License 2.0](LICENSE).
