# FREESTYLE CAR WORLD

An original mobile-first 3D street-tuning and freestyle car game project.

## Current prototype

The first prototype is a portrait-friendly 3D driving scene built with Three.js:
- Third-person camera behind a custom placeholder car
- Automatic acceleration
- Left and right touch steering
- Hold-to-boost control
- Speed HUD

## Run it

Open `index.html` from a local web server or enable GitHub Pages for this repository. The prototype loads Three.js as an ES module from jsDelivr, so an internet connection is required.

## Planned development

1. Refine the driving feel, drifting and road layouts.
2. Build the garage and car shop.
3. Add car customization: wheels, tires, body kits, paint, suspension and nitro.
4. Add coins, progression and balanced multiplayer race systems.
5. Package and test the Android APK.

## Project direction

The game focuses on freestyle/custom car culture: modified street cars, tuning, stance, drift and player creativity. The current car and scene are placeholders, not licensed real-world vehicle models.

## Important

This is an early browser prototype, not an APK yet. Android packaging and device testing come after the core prototype is stable.


## Firebase setup (starter)

The game prototype is configured to connect to the Firebase project using its public Web app configuration. Realtime Database rules are stored in `database.rules.json` and referenced by `firebase.json`.

The starter rules deny access by default. They allow an authenticated player to read and update only their own basic profile under `players/{uid}/profile`. They do **not** allow clients to edit GOLD, DIAMOND, race results, or matchmaking records. Those systems must be implemented with trusted server-side validation before being enabled.

Deploy the database rules from a trusted development environment with the Firebase CLI:

```bash
firebase login
firebase use freestyle-car-world
firebase deploy --only database
```

Google sign-in also requires the correct authorized domain in Firebase Authentication. Do not share account passwords or service-account private keys.

## Separate admin application

The player game and the private admin tool are separate applications. No admin screen or admin controls belong in the player game. The admin application will be planned and built separately after the game foundation.
