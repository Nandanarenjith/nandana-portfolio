# Nandana Renjith — Personal Portfolio Website

A clean, dark-themed personal portfolio website built with HTML, CSS, and vanilla JavaScript.

## 📁 File Structure

```
nandana-portfolio/
├── index.html       ← Main HTML file
├── style.css        ← All styles
├── script.js        ← Scroll animations & nav highlight
└── README.md        ← This file
```

## 🚀 How to Run in VS Code

### Option 1 — Live Server (Recommended)
1. Open VS Code
2. Install the **Live Server** extension (by Ritwick Dey) from the Extensions panel
3. Open the `nandana-portfolio` folder in VS Code
4. Right-click `index.html` → **"Open with Live Server"**
5. Your browser will open at `http://127.0.0.1:5500`

### Option 2 — Direct Open
1. Simply double-click `index.html` to open it in your browser

## ✏️ How to Customise

| What to change         | Where                          |
|------------------------|--------------------------------|
| Your name / bio        | `index.html` → hero section   |
| Contact links          | `index.html` → contact section |
| GitHub / LinkedIn URLs | `index.html` → nav & contact  |
| Projects               | `index.html` → projects section|
| Colors / fonts         | `style.css` → `:root` variables|
| Resume PDF link        | `index.html` → hero CTA button |

## 🎨 Color Customisation

In `style.css`, find the `:root` block and change:
```css
--accent: #e8ff47;   /* Yellow-green highlight — change to any color */
--bg: #0a0a0a;       /* Main background */
--text: #f0f0f0;     /* Main text color */
```

## 📄 Adding Your Resume PDF
Place your resume PDF in the same folder and update the link in `index.html`:
```html
<a href="YOUR_RESUME_FILENAME.pdf" target="_blank" class="btn btn-primary">View Resume</a>
```
