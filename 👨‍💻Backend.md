# DoubleScreener – Back-end

## Overview
The **Back-end** is the **visual HTML editor** where you design your page.  
It’s **drag & drop**, **CSS editable**, and supports **animations**.  

This is where all elements are created and styled before sending to the front-end preview.

---

## File Structure
/project
├── back-end.html → visual editor (includes JS)
├── back-end.css → editor styles


---

## Layout

### 1️⃣ Left Panel – Element Library
Contains all elements you can drag into the canvas:  
- **Text**  
- **Button**  
- **Image**  
- **Container/Box**  
- **Empty div**  
- **Animated element**

**Features:**  
- Drag elements into canvas  
- Elements are real HTML tags (`<p>`, `<button>`, `<img>`, `<div>`)

---

### 2️⃣ Center Panel – Canvas / Preview
- Area where elements are dropped  
- Elements can be **positioned freely**, **resized**, and **stacked**  
- Acts as the live building area of your page  

---

### 3️⃣ Right Panel – Properties / Settings
When selecting an element, edit:  
- **Content**: text, link, image URL  
- **CSS styles**: color, font, size, padding, margin, border, opacity, z-index  
- **Animations**: type, duration, delay, trigger  

**Animations Examples:**  
- fade-in  
- slide-left / right / up / down  
- zoom  
- bounce  

---

## Live Update
- Press **“Apply Changes”**  
- Back-end sends **HTML + CSS** to front-end  
- Communication via `localStorage` or `window.postMessage()`  
- Front-end updates **instantly** without refresh