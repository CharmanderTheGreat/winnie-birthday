# Winnie Birthday

Live Site: https://charmanderthegreat.github.io/winnie-birthday/

A standalone, single-file interactive birthday web application with client-side decryption and embedded media assets.

## Overview

This project bundles the layout, styling, audio, images, and personal birthday message into a single index.html file. All sensitive content and media payloads are encrypted using PBKDF2-HMAC-SHA256 key derivation and verified via HMAC-SHA256 before being rendered in the browser.

## Features

- Passcode-protected entry screen using the Web Crypto API
- Client-side decryption of embedded images, audio, and letter content
- Four-stage interactive flow covering photo gallery, bouquet display, personal letter, and microphone-enabled birthday candle
- Additive confetti canvas animation and persistent audio playback controls
- Zero external asset dependencies for static deployment

## Deployment

1. Open the repository settings on GitHub.
2. Navigate to the Pages section under Code and automation.
3. Set the source to Deploy from a branch, select the main branch and / (root) folder, and save.
