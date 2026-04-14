# 🐍 Lab: Vibe Coding "Cyber Snake"

Welcome, Class! Today you will experience **Vibe Coding**. Instead of writing every line manually, you will act as an **Architect and Reviewer**, guiding an AI to build a modern, neon-themed Snake game.

## 🎯 Objectives
1.  **Understand JavaScript Logic**: Use AI to generate code, then read and explain it.
2.  **Learn Local Storage**: Implement a persistent leaderboard that saves high scores even after refreshing.
3.  **Modular Development**: Separate your code into HTML, CSS, and JS files.

---

## 🚀 The Vibe Coding Prompt

Copy and paste the prompt below into your AI Coding Assistant (Antigravity, Claude, or GPT). 

> [!IMPORTANT]
> **Instructions for students**: You must read the code the AI gives you. If you don't understand a section, ask the AI to explain it further!

### The Prompt
```text
I want to build a modern, neon-styled "Cyber Snake" game using Vanilla JavaScript and HTML5 Canvas.

Please provide the code in three separate files:
1. index.html (structure)
2. style.css (vibrant neon aesthetics)
3. script.js (game logic)

Game Requirements:
- Use a HTML5 Canvas for the game board.
- The theme should be "Cyberpunk/Neon" (dark background, glowing lines, glitch effects on text).
- Include a "Start Screen" with an "INITIALIZE" button.
- Include a "Game Over" screen that shows the final score.
- Include a "Leaderboard" screen that displays the Top 5 scores.

JavaScript & Local Storage Requirements:
- Use Local Storage to save and retrieve the leaderboard data (key: "cyberSnakeLeaders").
- The snake should grow when eating food and increase speed every 10 levels.
- IMPORTANT: Add detailed comments to the JavaScript code explaining what each function and logic block does (e.g., how the game loop works, how collision is detected, and how Local Storage is handled).

Design Aesthetics:
- Use "Outfit" or "Inter" Google Fonts.
- Add a "Glitch" animation for the titles.
- Use glassmorphism (blur backgrounds) for the UI panels.
```

---

## 📝 Student Checklist
- [ ] **Setup**: Create a folder and the three empty files ([index.html](file:///c:/Users/5188/OneDrive/Documents/GitHub/javascript-snack-game/index.html), [style.css](file:///c:/Users/5188/OneDrive/Documents/GitHub/javascript-snack-game/style.css), [script.js](file:///c:/Users/5188/OneDrive/Documents/GitHub/javascript-snack-game/script.js)).
- [ ] **Prompt**: Run the prompt above and paste the results into your files.
- [ ] **Analyze**: Locate the `localStorage.setItem` and `localStorage.getItem` calls in [script.js](file:///c:/Users/5188/OneDrive/Documents/GitHub/javascript-snack-game/script.js).
- [ ] **Comment Review**: Do the comments help you understand the code? If not, ask the AI: *"Can you explain the Local Storage part in more detail with comments?"*
- [ ] **Verify**: Play the game, save a score, refresh the page, and check if the leaderboard still shows your name!

---

> [!TIP]
> **Pro Tip**: If the snake is too fast or the game is too hard, you can "vibe" with the AI to change the difficulty: *"Make the snake move 20% slower and increase the food size."*
