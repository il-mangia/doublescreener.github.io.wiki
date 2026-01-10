# 🖥️ DoubleScreener – Wiki

## Home

### What is DoubleScreener
**DoubleScreener** is a **PowerPoint/Canva-like HTML visual editor**, fully **local**, **open-source**, and **framework-free**, designed to work on **two screens**:

- 🛠 **Back-end** → visual editor (drag & drop)  
- 👁 **Front-end** → live final preview  

You can create HTML pages by dragging elements, styling them, adding animations, and seeing the results in **real time** on another screen.

### Key Features
- Drag & drop elements: text, buttons, images, containers  
- Style elements with CSS visually  
- Apply animations (fade, slide, zoom, bounce)  
- Instant live preview on a second screen  
- Fully local: no server needed, works in the browser  
- Easy to use for students, teachers, or anyone learning HTML/CSS  

---

## Back-end Documentation

### File Structure
/project <br>
├── back-end.html → visual editor (includes JS)<br>
├── back-end.css → styles for the editor<br>


### How it Works
- The front-end is **read-only**: users see the final page  
- Reads HTML + CSS from back-end via `localStorage` or `postMessage`  
- Updates automatically when the back-end sends new changes  
- Animations are active and functional  
- Ideal for presentations or second-screen previews  

### Features
- Live preview in real time  
- No editing tools, only final output  
- Works on any browser locally  
- Supports all elements created in back-end  

---


*DoubleScreener Backend - V1*