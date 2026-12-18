# Dragon Siege 3D

A 3D fire-breathing dragon flight game. Procedural sound (roar, wings, wind, crowd, fire) is synthesized live with the Web Audio API.
No ads, no tracking, no network calls. Only your best score is saved, in your browser.

## Files
- index.html: the whole game
- three.min.js: the 3D engine (three.js r128, bundled so it works offline)
- manifest.webmanifest, sw.js, icon-192.png, icon-512.png: install-to-phone and offline support
- README.md: this file

## Run on a computer
    python3 -m http.server 8000
then open http://localhost:8000

## Install on Android and iPhone
Upload this whole folder to any HTTPS host (Netlify Drop, GitHub Pages, Cloudflare Pages), then open the link on the phone.
- Android Chrome: menu, then Install app
- iPhone Safari: Share, then Add to Home Screen

## Controls
Keyboard: W/S climb and dive, A/D turn, Space burn, F homing fireball, Shift boost, M mouse steering, P pause.
Touch: left stick to fly, 🔥 hold to burn, ☄️ fireball, ⚡ boost. 🔊 button mutes sound.
Keep a red enemy inside the 🎯 ring to lock on: flames and fireballs then home in.
15 achievements are tracked on your device (Achievements button on the title screen).

## Store apps (optional)
Wrap this folder with Capacitor (npm i @capacitor/cli, npx cap init, npx cap add android / ios) to build an APK or IPA.
Google Play and the App Store need developer accounts.
