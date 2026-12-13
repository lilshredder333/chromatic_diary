# Chromatic Writer

A minimal, Word-inspired chromatic diary. Write a note, map characters to a personal colour palette, attach a photograph, and keep the original message alongside its colour composition.

## Features

- Local sign-up and sign-in profiles with PBKDF2 password hashing.
- Multiple editable chromatic keyboards per profile.
- Live character-to-colour rendering while writing.
- Palette extraction from an uploaded image using browser canvas colour sampling.
- Moments containing a title, original text, selected keyboard and photograph.
- A note information view that reveals the original, decoded message and note metadata.
- Local persistence with IndexedDB for notes and browser storage for profiles/keyboards.
- Responsive layout for desktop and mobile.

## Run

No build step or package manager is required. Serve this directory with any static HTTP server, then open `index.html`.

For example:

```bash
python3 -m http.server 8000
```

Open http://localhost:8000.

## Storage and account model

This version is deliberately client-only. Profiles, keyboard definitions and notes are stored in the current browser on the current device. There is no remote authentication, database, cross-device synchronisation or account recovery. Clearing browser site data removes local diary data. Do not treat this local profile system as production-grade server authentication.

Image palette extraction and image previews run locally in the browser; uploaded photographs are stored as data URLs in IndexedDB with their notes.

## Character mapping

The keyboard maps the supported character set in order to its colour list, wrapping around when the palette contains fewer colours than characters. The note info view preserves the original text so the composition can always be decoded.

## Deployment

The app is static-hosting friendly (for example GitHub Pages). Use HTTPS in deployment so browser cryptographic APIs and clipboard access are available where required.
