![Pocketpad](images/hero.png)

# Pocketpad

**Your phone becomes a mouse, a keyboard and a TV remote.**

Scan one QR code and your phone controls your computer. No app to install on the phone, no account, and nothing leaves your home Wi-Fi.

> The source code is private. It is available on request.

## What it does

- **Touchpad:** move, click, right-click, scroll with momentum, pinch to zoom, drag, and three-finger gestures to switch desktops
- **Keyboard:** type on the computer from the phone, with shortcut buttons for copy, paste, undo and more
- **Media:** play, pause, next and volume
- **Slides:** a big Next button, a timer and a black screen for presentations
- **TV remote:** controls Roku, Samsung and LG smart TVs on the same Wi-Fi
- Works on Windows, Mac and Linux, and with any phone browser

## Security

- **QR pairing:** each code works once and only for 10 minutes
- **Encryption:** every touch is encrypted with ChaCha20-Poly1305, with a key only the phone and computer know
- **Replay protection:** a recorded message can't be played back later
- **Lockout:** repeated wrong tries are blocked
- **Control:** the pairing page lists every paired phone, and one click removes it

## Screenshots

| Pairing page | Presentation mode |
|---|---|
| ![Pairing page](images/pairing.png) | ![Presentation mode](images/slides.png) |

## How it's built

- Python with only the standard library, nothing to install
- The phone page is plain JavaScript over WebSockets
- The encryption is implemented in both Python and JavaScript, with automated tests for the encryption, the QR codes and a full phone session

---

© 2026 Sacha. All rights reserved.
