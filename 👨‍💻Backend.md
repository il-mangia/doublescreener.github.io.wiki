# DoubleScreener – Backend

## Overview
The **Backend** is the **visual HTML editor** where you design your page.  
It’s **drag & drop**, **CSS editable**.  
This is where all elements are created and styled before sending to the front-end preview.

---

## File Structure
/project
├── back-end.html → visual editor (includes JS)
├── back-end.css → editor styles


---

## 🛠️ Element Manipulation
- **8-Way Resize Handles** - Resize from any direction
- **Precise Positioning** - X/Y coordinates with pixel accuracy
- **Layer Management** - Z-index control
- **Selection Guides** - Visual alignment helpers
- **Duplicate & Delete** - Easy element management

### 🎛️ Property Controls
- **Complete Style Control** - Colors, fonts, borders, shadows
- **Font Size Range** - 8px to 500px with multiple input methods
- **Text Alignment** - Left, center, right, justify
- **Opacity Control** - 0% to 100%
- **Border Customization** - Width, style, color, radius

### 📁 Page Settings
- **Background Control** - Solid colors or images
- **Typography Settings** - Font family and base size
- **Page Dimensions** - Full width or fixed sizes
- **Meta Information** - Page title and settings

### 💾 Storage & History
- **Auto-save** - Every change is saved automatically
- **Undo/Redo System** - 50-step history
- **LocalStorage Integration** - No server required
- **Data Export** - Copy HTML/CSS to clipboard

### Data Structure
┌─────────────────────────────────────────────────────────┐<br>
│ LocalStorage │<br>
├─────────────────────────────────────────────────────────┤<br>
│ • generatedPageHTML - Complete HTML document │<br>
│ • pageData - Array of element objects │<br>
│ • pageSettings - Page configuration │<br>
│ • lastUpdate - Timestamp for sync │<br>
└─────────────────────────────────────────────────────────┘<br>


### Element Object Structure
```json
{
  "id": "element-1700000000000-abc123",
  "type": "text",
  "x": 100,
  "y": 150,
  "width": 200,
  "height": "auto",
  "content": "<p>Your content here</p>",
  "styles": {
    "backgroundColor": "#ffffff",
    "color": "#333333",
    "fontSize": "16px",
    "fontWeight": "400",
    "textAlign": "left",
    "opacity": 1,
    "borderRadius": "0px",
    "borderWidth": "0px",
    "borderStyle": "solid",
    "borderColor": "#cccccc",
    "padding": "15px"
  },
  "zIndex": 1
}
```


## 🎯 Core Functionality

### Drag & Drop Workflow
1. **Component Selection** 
   - Browse components in left panel
   - Click and hold any component
   - Drag to canvas area

2. **Visual Feedback**
   - Component becomes translucent while dragging
   - Canvas highlights with blue dashed border
   - Cursor shows drop icon

3. **Precise Placement**
   - Release mouse to drop element
   - Automatic grid snapping (optional)
   - X/Y coordinates displayed in status bar

4. **Instant Activation**
   - Element appears immediately
   - Selected automatically
   - Property panel updates

## 🔮 Feature Roadmap

### Short-term (Next Release)
- [ ] Multi-select and group operations
- [ ] Copy/paste between sessions
- [ ] Enhanced text editor with formatting
- [ ] Basic animation controls

### Medium-term (Next 3 Months)
- [ ] Template library with categories
- [ ] Advanced alignment tools
- [ ] Responsive breakpoint editor
- [ ] Component nesting and hierarchies

### Long-term (Future Vision)
- [ ] Real-time collaboration
- [ ] Plugin system for custom components
- [ ] AI-assisted design suggestions
- [ ] Full project management system

---

*DoubleScreener Backend - V1*