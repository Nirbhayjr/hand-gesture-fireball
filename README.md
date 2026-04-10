# 🔥 Hand Gesture AR - Interactive Fireball Casting

**Real-time hand tracking with gesture recognition and interactive visual effects!**

A cutting-edge web application that uses machine learning to detect hand gestures in real-time and respond with stunning visual and audio feedback. Cast fireballs, create shockwaves, and interact with dynamic effects using just your hands!

## ✨ Features

- 🖐️ **Real-time Hand Detection** - Accurate multi-hand tracking with MediaPipe
- 🔥 **Fireball Casting** - Make a fist to shoot continuous streams of fireballs
- ✋ **Gesture Recognition** - Pinch, Peace Sign, Thumbs Up, Open Palm detection
- 🎨 **Dynamic Themes** - 6 beautiful color themes (Rainbow, Cyberpunk, Lava, Ocean, Galaxy, Fire)
- 🎵 **Audio Feedback** - Immersive sound effects for fireballs, zaps, and interactions
- 📊 **Live Metrics** - FPS counter, hand detection, latency, and gesture display
- 🎯 **Directional Aiming** - Fireballs follow your fist's pointing direction
- ✨ **Visual Effects** - Particle trails, shockwaves, motion blur, and glowing neon effects
- 📱 **Mobile Ready** - Responsive design works on desktop, tablet, and mobile devices
- 🚀 **No Installation** - Pure browser-based, all CDN dependencies

## 🎮 How to Play

### Quick Start
1. **Open** `index.html` in your browser (Chrome, Firefox, Firefox, Safari recommended)
2. **Click** "Enter Experience" button
3. **Grant** camera permissions when prompted
4. **Make a FIST** to shoot fireballs!

### Hand Gestures

| Gesture | Action | Effect |
|---------|--------|--------|
| **Fist** ✊ | Continuous Fireball Stream | 🔥 Fireballs shoot straight ahead |
| **Pinch** (Thumb + Index) 👌 | Shockwave Effect | ⚡ Electric shockwave at pinch point |
| **Peace Sign** ✌️ | Display Gesture | Shows on UI |
| **Thumbs Up** 👍 | Display Gesture | Shows on UI |
| **Open Palm** ✋ | Stop/Neutral | No fireballs |

### Movement Controls

- **Aim Your Fist** - Rotate your fist in any direction (up, down, sideways, diagonal)
- **Rapid Fire** - Hold fist and rotate for continuous aiming
- **Dual Wield** - Use both hands independently for dual fireballs
- **Speed Affects Power** - Faster hand movements create more particles

## 🎨 Color Themes

- **R** - Rainbow (cycling hues)
- **C** - Cyberpunk (red & cyan)
- **L** - Lava (hot orange & red)
- **O** - Ocean (cyan & blue)
- **G** - Galaxy (purple & magenta)
- **F** - Fire (orange & yellow)

Or click the theme buttons at the bottom!

## 🖥️ Browser Requirements

| Browser | Version | Status |
|---------|---------|--------|
| Google Chrome | 90+ | ✅ Full Support |
| Microsoft Edge | 90+ | ✅ Full Support |
| Mozilla Firefox | 88+ | ✅ Full Support |
| Safari | 15+ | ✅ Full Support |
| Opera | 76+ | ✅ Full Support |

**Required:** Webcam access and HTTPS (or localhost)

## 📋 Technical Stack

### Core Technologies
- **Hand Detection**: MediaPipe Hands ML Framework
- **Graphics**: HTML5 Canvas 2D API
- **Audio**: Web Audio API
- **Performance**: RequestAnimationFrame for 60 FPS rendering

### Key Libraries
- `@mediapipe/hands` - Hand pose detection
- `@mediapipe/camera_utils` - Webcam stream handling
- `@mediapipe/drawing_utils` - Landmark visualization
- `@mediapipe/control_utils` - UI controls

## 🔧 Features Breakdown

### Gesture Recognition System
- Advanced hand pose analysis using 21 landmarks per hand
- Multi-hand support (up to 2 hands simultaneously)
- Real-time gesture classification:
  - Fist detection (continuous finger-to-palm distance < 0.15)
  - Pinch detection (thumb-index distance < 0.08)
  - Peace sign, thumbs up, open palm detection

### Fireball System
- **Dynamic Spawning**: Continuous projectile generation while holding a fist
- **Direction Tracking**: Fireballs follow middle finger pointing direction
- **Motion Trails**: GPU-rendered motion blur trails
- **Life Cycle**: Progressive shrinking and fading (1.0 → 0.0)
- **Physics**: Gravity simulation with air resistance
- **Throttling**: 0.08s spawn rate for performance optimization

### Visual Effects
- **Particle System**: Sparks at fingertips and impact points
- **Ripple/Shockwave**: Concentric circle effects for pinch gesture
- **Motion Blur**: Hand movement trails with alpha fading
- **Shadow Effects**: Ambient glowing around fireballs
- **Color Cycling**: Theme-aware dynamic coloring
- **Composite Blending**: Screen blending for additive light effects

### Audio System
- **Continuous Hum**: Modulated tone based on hand distance
- **Fireball Whoosh**: Triangle wave sound effect on cast
- **Pinch Zap**: Sawtooth frequency sweep for shockwave
- **Volume Modulation**: Responsive to hand movements

### UI & Display
- **HUD Panel**: Real-time metrics (hands detected, FPS, latency, gesture, spread)
- **Performance Monitoring**: Gesture detection is smooth and responsive
- **Theme Switcher**: 6 interactive theme buttons
- **Start Overlay**: Beautiful gradient introduction screen
- **Tips Panel**: Interactive help with keyboard shortcuts

## 🚀 Performance Optimizations

- **Throttled Projectile Spawning**: Prevents memory overflow
- **Canvas Buffer Recycling**: Reuses main and background canvases
- **Composite Mode Switching**: Efficient blend mode usage
- **Matrix Rain Optimization**: Sparse character rendering
- **Motion Trail Limiting**: Maximum 12 trail points per projectile
- **GlobalAlpha Batching**: Minimizes context state changes

## 🎯 Usage Examples

### Single Hand Casting
1. Hold one hand in fist
2. Point your fist forward
3. Watch fireballs stream forward
4. Rotate your fist to aim

### Dual Wielding
1. Make both hands into fists
2. Each hand fires independently
3. Point them in different directions
4. Create a pattern of fire!

### Aiming Techniques
- **Up Blast**: Point fist upward → vertical fireball stream
- **Horizontal Sweep**: Rotate fist left/right → sweeping fire
- **Diagonal Attack**: Combine vertical & horizontal → diagonal blast
- **Rapid Adjustment**: Continuously rotate for continuous aiming

## 📊 Live Statistics

The top-left HUD shows:
- **Hands Detected**: Number of detected hands (0-2)
- **FPS**: Current frames per second
- **Latency**: Processing time in milliseconds
- **Gesture**: Current detected gesture
- **Spread**: Hand finger spread percentage (0-100%)
- **Speed**: Hand movement speed percentage

## 🎨 Customization Guide

### Modify Fireball Properties
```javascript
// In spawnProjectile() function:
vx: direction.x * (8 + Math.random() * 2),  // Speed
size: 14 + Math.random() * 6,               // Size
life: 1.0,                                  // Initial life
```

### Adjust Fist Sensitivity
```javascript
// In isFist() function:
return tips.every(tip => tip && getDist(palm, tip) < 0.15);  // Lower = stricter
```

### Change Theme Colors
```javascript
// In themes object:
'CustomTheme': (t, index, total) => `hsl(120, 100%, 50%)`
```

## 🐛 Troubleshooting

| Issue | Solution |
|-------|----------|
| Camera not working | Grant permissions, check HTTPS (or use localhost) |
| Poor hand detection | Ensure good lighting, use solid background |
| Fireballs not shooting | Make sure fingers are close together in fist |
| Low FPS | Close other browser tabs, check GPU usage |
| No sound | Enable audio in browser, check volume |
| Unstable gestures | Move hands more deliberately, avoid quick jerks |

## 📝 Browser Console Tips

- Check console for error messages: `F12` → Console tab
- Monitor performance: `F12` → Performance tab
- Test different networks: DevTools → Network tab

## 🤝 Contributing

Improvements welcome! Consider:
- Additional gestures (rock sign, ok sign, etc.)
- New visual effects (ice, lightning, rainbow)
- Particle collision detection
- Hand acceleration tracking
- Voice command integration

## 📄 License

MIT License - Feel free to use, modify, and distribute!

## 🙌 Credits

- **Hand Detection**: [MediaPipe](https://mediapipe.dev/)
- **Inspiration**: Comic book & anime magic systems
- **Technology**: TensorFlow.js, Web APIs

## 🎉 Have Fun!

This is a proof-of-concept for gesture-based interactive experiences. The possibilities are endless:
- Educational gesture training
- Interactive art installations
- Gaming interfaces
- Virtual reality training
- Accessibility tools

---

**Made with ❤️ for interactive AR experiences**

Questions? Issues? Star ⭐ this repo and let's build amazing things together!
