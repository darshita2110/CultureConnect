# Culture Connect

A Flutter app for exploring Indian cities through their food, traditional dress, history, culture and tourist places. City content is generated with the Gemini API.

## Features

- **AI city guides:** Gemini returns structured content for each category. Groq and built-in data act as fallbacks.
- **Images and summaries:** fetched from Pexels, Unsplash and Wikipedia, with image results cached in memory.
- **Maps:** tourist places shown with `flutter_map`.
- **Accounts:** email and Google sign-in through Firebase Auth.
- **Journal** page and theme switching.

## Tech stack

Flutter, Dart, Provider, Firebase Auth, Gemini API, Groq API, flutter_map

## Run it

1. Install [Flutter](https://docs.flutter.dev/get-started/install), then clone this repo.
2. Create the `.env` file that the app loads at startup and add your own API keys. Never commit this file.

   ```
   GEMINI_API_KEY=your_key
   GROQ_API_KEY=your_key
   UNSPLASH_ACCESS_KEY=your_key
   ```
3. Run:

   ```bash
   flutter pub get
   flutter run
   ```

## Project structure

```
lib/
  login/      sign-in, sign-up, password reset
  pages/      home, city detail, journal and category pages
  services/   Gemini, Groq, image, city and Wikipedia clients
  models/     city data models
  data/       built-in city list
```
