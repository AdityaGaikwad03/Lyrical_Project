# 🎶 Lyrical Project — Animated Song Lyrics Collection

Welcome to **Lyrical Project**, a visually captivating collection of **animated song lyric pages** made entirely with **HTML, CSS, and JavaScript**.  
Each page brings your favorite songs to life through smooth typewriter-style lyric animations, glowing themes, and immersive background effects.

---

## 🌟 Overview

The **Lyrical Project** transforms static lyrics into a cinematic, music-inspired experience.  
Every song has its own unique style, theme, and timing — giving you a mini “music video” effect right in your browser.

Built with simplicity and creativity in mind — no frameworks, no backend, just pure front-end art. 🎨✨

---

## 🧩 Features

| Feature | Description |
|----------|-------------|
| ⌨️ **Typewriter Animation** | Each lyric appears dynamically with smooth character-by-character timing. |
| 🌈 **Custom Themes** | Every song page has its own gradient background and color palette. |
| 🎵 **Per-Line Timing** | Adjustable delay and type speed for accurate rhythm-based lyric flow. |
| 💫 **Neon & Glow Effects** | Stylish text shadows and light animations for a modern look. |
| 🧊 **Glassmorphism UI** | Transparent, soft-edged cards with glowing effects. |
| 📱 **Responsive Design** | Works beautifully on mobile, tablet, and desktop. |
| 🎧 **Homepage Playlist** | A central index page lists all songs in a grid with interactive hover effects. |

---

## 🗂️ Folder Structure

📂 Lyrical_project
├── index.html # 🎵 Homepage (song list)
├── JaneNaTu.html # 🎶 Individual song lyric animation
├── PalPal.html
├── style.css # (Optional) Shared global styling
├── script.js # (Optional) Shared typewriter script
├── assets/ # Images, backgrounds, icons
└── README.md # This file 😄



---

## 🚀 How to Run the Project

1. **Clone this repository**
   ```bash
   git clone https://github.com/AdityaGaikwad03/Lyrical_Project
Navigate into the project

    **cd Lyrical_project**
Open the homepage
Double-click on index.html, or
Run with a local live server (recommended for smoother animations).

# If using VS Code
Right-click → "Open with Live Server"

🪄 How to Add a New Song Page
You can easily create your own animated lyric page by following these steps:
Duplicate an existing HTML file (e.g., jaane_na_tu.html).
Rename it to your song name (e.g., tera_zikr.html).
Inside the script tag update:

js

    const lyrics = [
    "Your first lyric line...",
    "Next line...",
    "And so on..."
    ];
    const delays = [1000, 1200, 1500]; // Time between lines
    const typeSpeed = 60; // Speed per character
    Adjust styling in the <style> section to create a new theme (colors, gradients, text shadows, etc.).
Add a link to the new song in index.html:

html

    <a href="tera_zikr.html" class="song">Tera Zikr</a>
🧠 Technologies Used
Technology	Purpose
HTML5	Structure of lyric and homepage files
CSS3	Styling, gradients, animations, and layout
JavaScript (ES6)	Typewriter effect and delay control
Google Fonts	Modern and elegant typography
Font Awesome / Emojis	Visual enhancement

💡 Customization Tips
Want To...	How To Do It
🎨 Change background	Edit the background property in CSS (linear-gradient, radial-gradient, or image)
⏱ Adjust timing	Update typeSpeed or delays array in JS
💫 Add sound	Include an <audio> element with controls
🪞 Use global styles	Move common CSS to style.css
🧠 Use shared JS	Move the animation code into script.js and import it

🎬 Demo Preview
You can include a preview GIF or screenshot of your homepage and lyric animation here.

scss
Copy code
![Lyrical Animation Preview](assets/demo.gif)
Example:

🧑‍🎤 Example Songs Included
🎧 Jaane Na Tu — Soft romantic vibe with yellow glow

🎵 Pal Pal — Calm theme with deep blue background

💖 Tum Hi Ho — Emotional gradient with slow typewriter flow

🌅 Kesariya — Sunset-inspired orange theme

🪩 Raabta — Elegant and neon minimalistic tone

🎶 Sun Saathiya — Soft pastel and dreamy glow

🌐 Live Demo
🔗 (Optional) — Add this after you host your project
View Live on GitHub Pages →

🧑‍💻 Author
👤 Developed by: Aditya Gaikwad
💛 Creative web designer passionate about bringing art and code together.

🪩 License
This project is licensed under the MIT License —
You’re free to modify, distribute, and use it for your own projects.

“Code your rhythm. Animate your lyrics. Feel your creation.” 🎵
— Aditya Gaikwad