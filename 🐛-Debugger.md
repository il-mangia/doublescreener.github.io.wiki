# DoubleScreener - Debug Sniffer Documentation

## 🐛 Debug Sniffer Tool
The Debug Sniffer is a powerful monitoring tool that provides real-time insight into DoubleScreener's data storage and system status. It's essential for troubleshooting, development, and understanding how data flows between the Backend and Frontend. This is not a sniffer.. it only debug data that backend page saves. More info for beckend [**in this wiki**](https://github.com/il-mangia/doublescreener.github.io/wiki/👨‍💻Backend).

## 🎯 Purpose & Use Cases

### Primary Functions
- **Real-time Monitoring**: Watch LocalStorage changes as they happen
- **Data Validation**: Verify that Backend saves data correctly
- **Troubleshooting**: Identify and fix data flow issues
- **Development**: Test and debug new features
- **Education**: Understand DoubleScreener's data architecture

### When to Use the Debug Sniffer
1. **Frontend not updating** - Check if data is being saved
2. **Elements not appearing** - Verify element data structure
3. **Performance issues** - Monitor data size and frequency
4. **Development work** - Test new features
5. **Learning the system** - Understand data flow

## 📊 Data Analysis Features

### Size Monitoring
Data Size Tracking:
• generatedPageHTML: 2,048 characters (1.9 KB)
• pageData: 512 characters (0.5 KB)
• pageSettings: 128 characters (0.1 KB)
• Total: 2.7 KB / 5 MB available

Trend Analysis:
• HTML size growing: +200 chars last update
• Element count: 3 elements (+1 recently)
• Update frequency: Every 30-60 seconds

### Validation Checks
HTML Validation:<br>
✅ Contains <!DOCTYPE html><br>
✅ Has < html > opening tag<br>
✅ Has < head > section<br>
✅ Has < body > section<br>
✅ Contains frontend.css reference<br>
✅ Contains Font Awesome CDN<br>
❓ Contains generated elements (3 expected)<br>

JSON Validation:<br>
✅ pageData is valid JSON<br>
✅ Contains array of elements<br>
✅ Each element has required fields<br>
✅ Styles object properly structured<br>
✅ IDs are unique<br>

Timestamp Analysis:<br>
✅ lastUpdate is valid timestamp<br>
✅ Recent (2 minutes ago)<br>
✅ Monotonically increasing<br>
✅ Properly saved by Backend<br>

### Health Scoring System
System Health Score: 98/100

Breakdown:
• Data Integrity: 25/25
• Update Frequency: 24/25
• Storage Efficiency: 25/25
• Cross-tab Sync: 24/25

Issues Found: None

Recommendations:
• All systems operating normally
• Consider clearing old data if > 1MB

## Diagnostic Tools
## 🔧 Built-in Tests

### 1. Frontend Test

Opens the currently generated HTML in a new window.

JavaScript function:

function testFrontendView() {
    const html = localStorage.getItem('generatedPageHTML');
    if (html) {
        const testWindow = window.open();
        testWindow.document.write(html);
        testWindow.document.close();
    } else {
        alert('No HTML data found!');
    }
}

---

### 2. Data Export

Exports all DoubleScreener data as a downloadable JSON file.

JavaScript function:

function exportAllData() {
    const data = {
        generatedPageHTML: localStorage.getItem('generatedPageHTML'),
        pageData: localStorage.getItem('pageData'),
        pageSettings: localStorage.getItem('pageSettings'),
        lastUpdate: localStorage.getItem('lastUpdate'),
        timestamp: Date.now(),
        allData: {}
    };

    const dataStr = JSON.stringify(data, null, 2);
    const dataBlob = new Blob([dataStr], { type: 'application/json' });
    const url = URL.createObjectURL(dataBlob);

    const a = document.createElement('a');
    a.href = url;
    a.download = `doublescreener-export-${Date.now()}.json`;
    document.body.appendChild(a);
    a.click();
    document.body.removeChild(a);
    URL.revokeObjectURL(url);
}

---

### 3. Quick Console Commands

Global Debug Object: window.debugBuilder

Available commands:

• debugBuilder.refresh() – Force refresh all data  
• debugBuilder.getHTML() – Get current HTML  
• debugBuilder.getElements() – Get parsed elements  
• debugBuilder.clearBuilderData() – Clear only builder data  
• debugBuilder.testFrontend() – Test frontend rendering

Example usage:

> debugBuilder.getElements()  
Returns array of element objects

> debugBuilder.testFrontend()  
Opens current page in new window

---

## 📊 Diagnostic Reports

### Comprehensive System Report

Report Time: 2024-01-10 19:15:00  
Session Duration: 5 minutes  
Total Updates Detected: 3

Storage Analysis:
• Total Keys: 4  
• Total Size: 2.7 KB  
• Largest Key: generatedPageHTML (2.0 KB)  
• Oldest Data: 5 minutes ago

Performance Metrics:
• Average Update Interval: 45 seconds  
• Maximum Update Size: +500 chars  
• Minimum Update Size: +50 chars  
• Data Change Frequency: High

Issues Detected: None  
Recommendations: None

---

## 🚨 Troubleshooting Guide

### Problem: No HTML data found

Possible Causes:
1. Backend never saved data
2. LocalStorage cleared
3. Different browser or domain
4. Corrupted data

Solutions:
1. Open Backend and click Publish
2. Check browser console for errors
3. Verify same domain
4. Clear all data and retry

---

### Problem: JSON parse error

Error example:
SyntaxError: Unexpected token ' in JSON

Solutions:
1. Clear all data
2. Check Backend for infinite loops
3. Export data before clearing
4. Restart browser session

---

### Problem: Frontend not updating

Diagnostic Steps:
1. Check Debug Sniffer updates
2. Verify lastUpdate changes
3. Test Frontend View
4. Check console errors

If updates exist:
→ Frontend polling issue

If no updates:
→ Backend not saving

---

### Problem: Elements not appearing

Checklist:
• pageData contains elements
• Valid coordinates
• Proper CSS styles
• HTML contains element divs

Common issues:
• Negative coordinates
• Invalid CSS
• Missing content
• Duplicate IDs

---

## 🧪 Step-by-Step Debugging

### Scenario: Page not rendering

1. Open Debug Sniffer
2. Check generatedPageHTML exists
3. Test Frontend View
4. Validate pageData
5. Verify timestamps

---

### Scenario: Performance issues

1. Check data sizes
2. Check update frequency
3. Monitor browser memory

---

## 📈 Advanced Features

### Real-time Monitoring

Live Data Stream:

19:15:00 – pageData update (+1 element)  
19:15:02 – HTML update (+200 chars)  
19:15:30 – pageSettings update  
19:16:00 – Full page save

Indicators:
• Green: Normal  
• Yellow: Warning  
• Red: Error  
• Blue: Manual refresh

---

### Alert System

Automated Alerts:
• HTML size > 1MB  
• No updates for 5 minutes  
• JSON parse error  
• Storage > 80%  
• All systems normal

---

## 🔧 Developer Integration

Debug API Endpoints:
GET /api/debug/status  
GET /api/debug/storage  
GET /api/debug/health  
POST /api/debug/clear

WebSocket Events (future):
• storage:update  
• system:alert  
• debug:command

---

## 🔮 Future Enhancements

• WebSocket monitoring  
• Performance profiling  
• Visual diff  
• Automated testing  
• Browser extension  
• CLI tools  
• Remote debugging  
• Team collaboration

---

## 📋 Best Practices

• Keep Debug Sniffer open during dev  
• Export before major changes  
• Clear test data regularly  
• Monitor performance  
• Document issues

---


*DoubleScreener Backend - V1*