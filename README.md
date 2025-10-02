# CineSync — Movie Group App (React Native + Expo + Firebase)

Collaborative movie lists for friends: invite people, search movies, vote, and pick something fair for everyone.

> Portfolio snapshot: secrets are loaded via `.env` (see `.env.example`). No keys in the repo history.

## Features
- Group invites & join via token
- Movie search + details (OMDb)
- Like/dislike voting with a **“fairness”** sort
- Authenticated routes (login / signup)
- Real-time data with Firebase

## Tech Stack
- **React Native (Expo, TypeScript, expo-router)**
- **Firebase** (Auth, Firestore, Security Rules)
- **OMDb API** for metadata

## Setup (optional)
```bash
cd cinesync
npm install
cp .env.example .env   # add your own OMDB_API_KEY and Firebase values
npx expo start         # press “w” for web or scan with Expo Go
