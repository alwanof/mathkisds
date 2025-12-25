# Count with Me! 🔢

An interactive, kid-friendly web game that teaches children to count in multiples of 3, 4, or 5 — both forward and backward!

![Count with Me Screenshot](https://img.shields.io/badge/Made%20with-❤️-red) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-38B2AC?logo=tailwindcss&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

## 🎮 How to Play

1. **Choose Your Challenge**: Pick whether to count by 3s, 4s, or 5s
2. **Follow the Pattern**: The game shows two starting numbers (e.g., 9 → 12)
3. **Enter the Next Number**: Type what comes next in the sequence
4. **Complete 10 Numbers**: Answer all 10 correctly to win!

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🎯 **Three Counting Modes** | Practice multiples of 3, 4, or 5 |
| ⬆️⬇️ **Bidirectional** | Random forward or backward sequences |
| ❤️ **3 Attempts per Question** | Forgiving gameplay for young learners |
| ⭐ **Score Tracking** | Simple scoring system (0-10) |
| 🔊 **Sound Effects** | Audio feedback for correct/wrong answers |
| 🎉 **Celebration Animation** | Confetti explosion on completion |
| 📱 **Mobile-First Design** | Works great on phones and tablets |

## 🚀 Getting Started

### Option 1: Open Directly
Simply open `index.html` in any modern web browser — no server required!

```bash
# macOS
open index.html

# Windows
start index.html

# Linux
xdg-open index.html
```

### Option 2: Use a Local Server
```bash
# Python 3
python -m http.server 8000

# Node.js (with npx)
npx serve .
```

Then navigate to `http://localhost:8000`

## 🎨 Design Philosophy

- **Kid-Friendly**: Large buttons, bright colors, playful fonts (Fredoka)
- **Encouraging**: Positive feedback even when wrong ("Keep going! 💪")
- **Accessible**: High contrast, clear visual hierarchy
- **Engaging**: Animations, sounds, and visual rewards

## 📋 Game Rules

- **Number Range**: All sequences stay within 0-100
- **No Negatives**: Backward sequences stop at 0
- **Attempts**: 3 tries per number before revealing the answer
- **Progression**: Answer 10 numbers to complete a round

## 🛠️ Technical Details

- **Pure HTML/CSS/JS**: No build tools required
- **Tailwind CSS**: Via CDN for styling
- **Web Audio API**: Synthesized sound effects (no audio files)
- **Zero Dependencies**: Single file, works offline after first load

## 📁 Project Structure

```
math/
├── index.html    # Complete game (single file)
└── README.md     # This file
```

## 🎵 Sound Effects

The game uses the Web Audio API to generate sounds programmatically:
- **Correct Answer**: Ascending chord (C-E-G)
- **Wrong Answer**: Descending buzz
- **Button Click**: Quick pop
- **Celebration**: Ascending scale

## 📱 Browser Support

- ✅ Chrome/Edge (recommended)
- ✅ Safari
- ✅ Firefox
- ✅ Mobile browsers (iOS Safari, Chrome Android)

## 📄 License

MIT License — feel free to use, modify, and share!

---

Made with ❤️ for young mathematicians

