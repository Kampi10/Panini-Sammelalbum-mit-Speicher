# WM 2026 Sticker Manager Cloud

## Funktionen
- Google Login
- Firebase Cloud Speicherung
- Synchronisierung zwischen Geräten
- GitHub Pages kompatibel

## Einrichtung

1. Firebase Projekt erstellen:
https://console.firebase.google.com

2. Authentication aktivieren:
- Google Login

3. Firestore Database aktivieren

4. Firebase Config in index.html einfügen

5. GitHub Repository erstellen

6. index.html hochladen

7. GitHub Pages aktivieren:
Settings -> Pages

## Firestore Regeln

rules_version = '2';

service cloud.firestore {

match /databases/{database}/documents {

match /users/{userId} {

allow read, write:
if request.auth != null
&& request.auth.uid == userId;

}

}

}
