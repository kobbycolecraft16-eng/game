# STREET LEGENDS: WANTED

A cross-platform browser-based 3D street-racing prototype built with Three.js. Designed for Windows keyboard play and mobile touch controls.

## Run
Open [index.html](./index.html) in a modern browser with an internet connection. Three.js is loaded as an ES module from jsDelivr. If local file restrictions block modules, run the folder through a static server such as VS Code Live Server.

## Controls
### Windows
- **W / Up Arrow** — accelerate
- **S / Down Arrow** — brake / reverse
- **A, D / Left, Right Arrows** — steer
- **Space** — drift
- **G** — open garage
- **C** — switch camera
- **R** — reset car

### Mobile
On-screen left/right, gas, brake and drift buttons are provided. Use landscape orientation for a wider view.

## Prototype features
- Procedural night city circuit with buildings, illuminated windows and street lights
- Third-person chase and forward camera views
- Procedural sports coupe with metallic paint, clear coat, glass, wheels and lighting
- Paint colour, engine power, grip and drift setup customization
- Wet and gravel road sections with different handling
- Fictional pursuit alert levels and following police AI
- Reputation points from driving and drift activity
- Responsive HUD and touch controls

## Current scope and limitations
This is a playable browser prototype, not yet a native Unreal Engine 5 project or a packaged Windows/mobile app. It uses procedural geometry and simplified arcade vehicle physics. The police system is a game mechanic. Production-ready vehicle models, audio, save data, richer career events, accessibility settings, performance profiling and native packaging remain future work.

## Platform targets
- **Windows:** desktop Chrome, Edge or Firefox with keyboard.
- **Mobile:** Android/iOS browser with WebGL and touch support.
- Keep the device and browser updated; a stable internet connection is needed to load Three.js from the CDN.
