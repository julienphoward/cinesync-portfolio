# CineSync — Movie Group App (React Native + Expo + Firebase)

Collaborative movie lists for friends: invite people, search movies, vote, and pick something fair for everyone.

> **Portfolio snapshot:** Secrets are loaded via `.env` (see `.env.example`). No keys in the repo history.

---

## Features
- Group invites & join via token  
- Movie search + details (OMDb)  
- Like/dislike voting with a **“fairness”** sort  
- Authenticated routes (login / signup)  
- Real-time data with Firebase  

## Tech Stack
- **React Native** (Expo, TypeScript, `expo-router`)  
- **Firebase** (Auth, Firestore, Security Rules)  
- **OMDb API** for metadata  

## Setup (optional)
```bash
cd cinesync
npm install
cp .env.example .env   # add your own OMDB_API_KEY and Firebase values
npx expo start         # press “w” for web or scan with Expo Go
```
If Expo warns about SDK versions, run `npx expo install --check` and accept suggested upgrades.

## Environment Variables
The app reads these from `.env`:
```env
OMDB_API_KEY=your_api_key_here
FIREBASE_API_KEY=your_firebase_key_here
FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
FIREBASE_PROJECT_ID=your_project_id
FIREBASE_STORAGE_BUCKET=your_project.appspot.com
FIREBASE_MESSAGING_SENDER_ID=your_sender_id
FIREBASE_APP_ID=your_app_id
```

## Project Structure
```
cinesync/
  app/                 # expo-router routes (index, login, group, etc.)
  components/          # shared UI
  services/            # MovieService (OMDb), helpers
  FirebaseConfig.ts    # Firebase init (uses env vars)
```

## My Role (Julien Howard)
- Integrated **OMDb** (API client, search, details screens)  
- Built **group invite** flow + Firestore rules  
- Implemented **voting + “fairness”** ranking  
- Wrote setup docs and moved secrets to **.env** (with history scrub)  
## Screenshots

<table>
  <tr>
    <td align="center">
      <img src="cinesync/assets/screen-home.png" width="240" alt="Home screen with groups and lists" /><br/>
      <sub>Home / Groups</sub>
    </td>
    <td align="center">
      <img src="cinesync/assets/screen-search.png" width="240" alt="Search results for movies" /><br/>
      <sub>Search</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="cinesync/assets/screen-details.png" width="240" alt="Movie details page" /><br/>
      <sub>Details</sub>
    </td>
    <td align="center">
      <img src="cinesync/assets/screen-fairness.png" width="240" alt="Fairness filter in action" /><br/>
      <sub>Fairness Filter</sub>
    </td>
  </tr>
</table>


## Security
- `.env` is git-ignored; use **`.env.example`** for required variables.  
- Historical exposed key removed via repository rewrite.  

## Credits
Edmund Xu · Mariah Balandran · Daniel Villalon · Bryce Takaha

## License
MIT
