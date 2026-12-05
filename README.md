# GrindTime Bowling

Wii-style bowling for the TV. Your phone is the controller.

1. Open the site in Chrome on a laptop and cast the tab to the TV (Chrome menu → Cast → Cast tab).
2. Each player scans the QR code with their phone camera, types a name, and taps **Join**. Tap **Allow** when asked about motion.
3. On your turn, use the arrows to line up, then hold the red button, swing, and let go. Twist your wrist at release to hook the ball.

- `index.html` is the TV screen. `play.html` is the phone controller.
- Phones connect to the TV peer-to-peer through PeerJS. Everyone should be on the same Wi-Fi.
- If a phone has no motion sensors, the controller switches to flick mode.
- Laptop keys: arrow keys aim, F is full screen, M mutes. You can also flick upward with the mouse.
