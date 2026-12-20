# AAKAAR Dance Studio — Play Store AAB & GitHub Actions Setup Guide

या पॅकेजमध्ये तुमचं पूर्ण **Aakaar App (`index.html`)**, **PWA Manifest (`manifest.json`, `sw.js`)**, **Bubblewrap Config (`twa-manifest.json`)** आणि **Auto-AAB GitHub Action (`.github/workflows/build-aab.yml`)** सगळं तयार करून दिलं आहे.

## Step 1: GitHub Repository मध्ये अपलोड करा
1. GitHub वर एक नवीन Repository बनवा (उदा. `aakaar-app`).
2. या ZIP मधील **सर्व फाईल्स आणि फोल्डर्स** (`.github` आणि `.well-known` सहित) त्या repo मध्ये `main` ब्रांचवर अपलोड करा.
3. जर तुमची होस्टिंग लिंक `akardancestudio.com` ऐवजी दुसरी असेल (उदा. `username.github.io/aakaar-app`), तर `twa-manifest.json` मधील `host`, `iconUrl`, `maskableIconUrl`, `webManifestUrl`, आणि `fullScopeUrl` मध्ये फक्त तुमची डोमेन लिंक बदला.

## Step 2: Signing Keystore तयार करा (फक्त एकदाच)
तुमच्या कॉम्प्युटरवर टर्मिनलमध्ये ही एकच कमांड चालवा:
```bash
keytool -genkey -v -keystore android.keystore -alias aakaar -keyalg RSA -keysize 2048 -validity 10000
```
त्यानंतर त्या `android.keystore` फाईलला Base64 मध्ये रूपांतरित करा:
```bash
base64 -w 0 android.keystore > keystore_base64.txt
```
*(Mac वर `base64 -i android.keystore > keystore_base64.txt` वापरा.)*

## Step 3: GitHub Secrets मध्ये ४ गोष्टी सेव्ह करा
तुमच्या GitHub Repo मध्ये जा: **Settings → Secrets and variables → Actions → New repository secret** आणि हे ३ Secrets टाका:
- `ANDROID_KEYSTORE_BASE64`: `keystore_base64.txt` मधील पूर्ण टेक्स्ट
- `KEYSTORE_PASSWORD`: तुम्ही Step 2 मध्ये ठेवलेला Keystore पासवर्ड
- `KEY_PASSWORD`: तुम्ही Step 2 मध्ये ठेवलेला Key पासवर्ड

## Step 4: `.aab` फाईल डाउनलोड करा
1. GitHub वर **Actions** टॅब उघडा → **Build Signed Android AAB (AAKAAR App)** → **Run workflow** वर क्लिक करा.
2. २–३ मिनिटांत बिल्ड हिरव्या टिकसह पूर्ण होईल.
3. खाली **Artifacts** मधून **`aakaar-playstore-aab`** (`app-release-bundle.aab`) डाउनलोड करा आणि थेट **Google Play Console** वर अपलोड करा!

## Step 5: Browser Bar लपवण्यासाठी (Digital Asset Links)
Google Play Console मध्ये **Setup → App signing** मधून **SHA-256 certificate fingerprint** कॉपी करून `.well-known/assetlinks.json` मध्ये पेस्ट करा. यामुळे अँड्रॉइडवर ॲप पूर्णपणे फुल-स्क्रीन (ॲड्रेस बारशिवाय) उघडेल.
