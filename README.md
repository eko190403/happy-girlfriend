# 🌺 Romantic Girlfriend's Day Card 🌺

This project is a beautiful, romantic webpage dedicated to celebrating Girlfriend's Day. It features a modern design with smooth animations, floating hearts, and interactive elements to express love and appreciation.

## ✨ Features

- **Romantic Design**: Beautiful color scheme (pink, purple, gold) with elegant typography.
- **Smooth Animations**: Scroll animations, fading effects, and interactive elements.
- **Floating Hearts Background**: Animated hearts floating across the screen.
- **Particle Effects**: Sparkles and glowing effects for a magical atmosphere.
- **Interactive Envelope**: Click to open a heartfelt letter.
- **Photo Gallery**: Grid of couple photos with lightbox view.
- **Countdown Timer**: Shows the time until the next significant date.
- **Audio Player**: Integrated music with play/pause controls.
- **Responsive Design**: Looks great on desktop and mobile devices.

## 📂 Project Structure

```
/happy
├── index.html               # Main application file
├── style.css                # Custom styles
├── script.js                # JavaScript functionality
├── bg-music.mp3             # Background music (not included, needs to be added)
├── foto1.png                # Photo 1
├── foto2.png                # Photo 2
├── foto3.jpeg               # Photo 3
└── README.md                # Project documentation
```

## 🛠️ Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- (Optional) XAMPP or any local server to run the project

### Installation

1. **Clone the repository** (or download the files)
2. **Add background music**:
   - Place your MP3 file in the root directory
   - Rename it to `bg-music.mp3` (or update `bg-music.mp3` in `index.html`)
3. **Add photos**:
   - Place your photos in the root directory
   - Rename them to `foto1.png`, `foto2.png`, `foto3.jpeg` (or update `img src` in `index.html`)

### Run the Application

**Method 1: Using Local Server (XAMPP)**

1. Start Apache in XAMPP
2. Copy the `happy` folder to `htdocs` directory
3. Open your browser and go to: `http://localhost/happy/`

**Method 2: Using Live Server (VS Code extension)**

1. Open `index.html` in VS Code
2. Right-click on `index.html`
3. Select "Open with Live Server"

**Method 3: Opening Directly**

1. Double-click `index.html`
2. The browser will open `file:///...` (some features like audio may be restricted)

## 🎵 How to Change Music

To change the background music:

1. Prepare your MP3 file
2. Place it in the project folder
3. Open `index.html` and find the `<audio>` element:
   ```html
   <audio id="bgMusic" loop>
       <source src="your-music.mp3" type="audio/mpeg">
       Your browser does not support the audio element.
   </audio>
   ```
4. Update the `src` attribute with your file name

## 📸 How to Change Photos

To change the photos:

1. Prepare your image files
2. Place them in the project folder
3. Open `index.html` and find the `<img>` tags:
   ```html
   <img src="new-foto1.png" alt="Foto 1">
   <img src="new-foto2.jpg" alt="Foto 2">
   <img src="new-foto3.jpeg" alt="Foto 3">
   ```
4. Update the `src` attributes with your file names

## 🎨 How to Customize Colors

To change the color scheme:

1. Open `style.css`
2. Modify the color variables in the `:root` section:
   ```css
   :root {
       --primary-pink: #ff6b9d;
       --secondary-pink: #ff8FAB;
       --accent-gold: #ffd700;
       --bg-dark: #0a0a0f;
       --bg-gradient: radial-gradient(ellipse at 50% 30%, rgba(255, 107, 157, 0.08) 0%, transparent 60%);
       /* ... more variables ... */
   }
   ```
3. Update other color values throughout the CSS as needed

## ⚙️ How to Change Text

To change the text content:

1. Open `index.html`
2. Find the text elements you want to modify
3. Edit the content directly in the HTML

**Common text locations:**
- Hero section: `<h1 class="hero-title">`
- Letter: `<h2 class="letter-heading">`, `<p>` tags
- Countdown section: `<div class="countdown-content">`
- Final section: `<p class="final-subtext">`

## 📁 File Descriptions

- **index.html**: The main HTML file containing all content and structure.
- **style.css**: The main CSS file containing styles and animations.
- **script.js**: The main JavaScript file containing all interactivity and logic.
- **bg-music.mp3**: Background music for the page (requires user-provided file).
- **foto1.png, foto2.png, foto3.jpeg**: Sample photos (require user-provided files).

## 🔑 Customization Reference

| Feature             | File | Element/Property | Description                           |
|---------------------|------|------------------|---------------------------------------|
| Background Music    | `index.html` | `<audio>` | Update `src` with your MP3 file |
| Photos              | `index.html` | `<img>` | Update `src` with your image files |
| Primary Color       | `style.css` | `:root --primary-pink` | Main pink color |
| Accent Color        | `style.css` | `:root --accent-gold` | Gold color for highlights |
| Countdown Target    | `script.js` | `new Date()` | Set your target date |
| Heart Colors        | `style.css` | `.floating-heart` | Change text content in CSS |
| Sparkle Colors      | `style.css` | `.sparkle` | Change text content in CSS |

## 🎯 Countdown Target

The countdown is set to the next occurrence of Girlfriend's Day (April 19th) based on the current date.

You can change the target date in `script.js`:
```javascript
const girlfriendDay = new Date(today.getFullYear(), 3, 19); // April 19th
if (today > girlfriendDay) {
    girlfriendDay.setFullYear(today.getFullYear() + 1);
}
```

## 🔄 How to Redeploy

To update the website on a server:

1. Make your changes in the files
2. Upload the updated files to your server
3. Clear any browser cache if needed

## 🎯 License

This project is for personal use only. Feel free to modify and customize it for your special someone.

## 📝 Notes

- This project uses **CSS Custom Properties** (variables) for easy color management.
- All animations use **CSS transitions and keyframes** for smooth performance.
- **Lazy loading** is enabled for images to improve performance.
- The project is **fully responsive** and tested on different screen sizes.

## 📞 Support

For any questions or issues, please refer to the code comments or update the files with your own content.

---
