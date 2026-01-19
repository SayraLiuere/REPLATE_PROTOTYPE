# Mobile App Phone Frame

A beautiful mobile app wrapper with a phone frame that makes any HTML content look like a native mobile app.

## Features

- 📱 Realistic iPhone-style phone frame
- 🎨 Modern design with notch and status bar
- 📊 Dynamic status bar with time and battery indicator
- 📱 Responsive design - adapts to different screen sizes
- 🔄 Can embed external HTML content
- ✨ Smooth scrolling and touch-friendly

## Usage

### Option 1: Direct Content
Edit the `index.html` file and replace the content inside the `app-content` div with your HTML.

### Option 2: Load External HTML
Add a `content` parameter to the URL:
```
index.html?content=your-file.html
```

### Option 3: Embed Your HTML
Copy your existing HTML content and paste it inside the `<div class="app-content" id="appContent">` section.

## Customization

- **Colors**: Modify the CSS variables and color values
- **Frame Style**: Adjust the `.phone-container` styles
- **Status Bar**: Customize the `.status-bar` section
- **Content Area**: Style the `.app-content` section

## Browser Support

Works on all modern browsers (Chrome, Firefox, Safari, Edge).
