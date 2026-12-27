# MEDNEXUS 360° — Android Studio Project
**SMCH IDA | Intern Doctors' Association (2026–2027)**  
**Dr. Omar – Dr. Tareq Panel | Southern Medical College & Hospital**

This Android Studio (Kotlin + WebView) project wraps the audited **MEDNEXUS 360°** web prototype (`app/src/main/assets/mednexus_360.html`) into an installable Android app.

## Option 1: Build APK in Android Studio
1. Extract this ZIP and open the folder in **Android Studio** (Giraffe / Hedgehog / Jellyfish or newer).
2. Wait for **Gradle Sync** to finish (requires internet once to fetch AndroidX & Material libraries).
3. Go to **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. Once built, click **locate** to get `app-debug.apk` and install it on your Android phone.

## Option 2: Build APK Without Installing Android Studio (GitHub Actions)
1. Create a new GitHub repository and upload all files from this folder.
2. Open the **Actions** tab → select **Build MEDNEXUS 360 APK**.
3. Run the workflow (runs automatically on push to `main`).
4. Download `MEDNEXUS-360-debug-apk` from the workflow Artifacts.

## Next Production Step
Connect the UI to **Supabase** using the accompanying `mednexus_360_schema.sql` for real login, multi-user cloud storage, and cross-device sync.
