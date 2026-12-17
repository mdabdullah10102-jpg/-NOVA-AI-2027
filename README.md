# NOVA AI 2027 (core build, v0.1)

## 1. Backend (Python 3.10+)
    cd backend
    pip install -r requirements.txt
    cp .env.example .env    # fill in all three values
    uvicorn main:app --env-file .env --host 0.0.0.0 --port 8000
The app requires HTTPS, so deploy to a host that provides it or use an HTTPS tunnel. Keep `nova.db` on persistent storage.

## 2. Android
Open `android/` in Android Studio, let it sync, then run on a phone (Android 8+).
APK: Build > Build APK(s). AAB: Build > Generate Signed App Bundle.
In the app, open Settings and enter the server address and your NOVA_TOKEN.

## Memory commands
`/remember <fact>`, `/memory`, `/forget <number>`, `/forget all` (also deletes history).

## Not yet built
User accounts, OpenAI and other providers, model picker, image and document attachments, conversation list,
regenerate button, home, memory and prompt-history screens, saved prompts, Bengali UI text, animations, app icon,
automated tests, PostgreSQL.
