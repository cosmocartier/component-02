# 24/7 Artists Image Trail Animation

A sophisticated interactive web experience that creates a dynamic mouse trail effect using artist images. This project demonstrates advanced CSS animations, JavaScript performance optimization, and creative web interactions.

## 🎨 Features

- **Interactive Mouse Trail**: Images follow your mouse cursor with smooth interpolation
- **Layered Animation System**: Each image is split into 10 horizontal layers that animate with staggered timing
- **Responsive Design**: Automatically adapts to desktop/tablet viewports
- **Performance Optimized**: Uses `requestAnimationFrame` for smooth 60fps animations
- **Memory Management**: Automatic cleanup of old trail images to prevent memory leaks
- **Smooth Transitions**: Custom easing curves for natural motion feel

## 🛠️ Technology Stack

- **Frontend**: Vanilla JavaScript (ES6+)
- **Build Tool**: Vite 6.3.5
- **Styling**: CSS3 with advanced animations
- **Fonts**: IBM Plex Mono (Google Fonts)
- **Images**: 20 high-quality artist images (JPEG format)

## 📁 Project Structure

```
cg-247artists-trail/
├── index.html          # Main HTML file
├── script.js           # Core JavaScript functionality
├── styles.css          # Styling and animations
├── package.json        # Dependencies and scripts
├── vite.config.js      # Vite configuration
├── public/             # Static assets
│   ├── hero.jpg        # Background hero image
│   ├── img1.jpeg       # Trail images (1-20)
│   ├── img2.jpeg
│   └── ...             # (img3.jpeg through img20.jpeg)
└── README.md           # This file
```

## 🚀 Quick Start

### Prerequisites

- **Node.js** (version 16 or higher)
- **npm** or **yarn** package manager

### Installation

1. **Clone or download the project**
   ```bash
   git clone <repository-url>
   cd cg-247artists-trail
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Start development server**
   ```bash
   npm run dev
   # or
   yarn dev
   ```

4. **Open your browser**
   - Navigate to `http://localhost:5173` (or the URL shown in terminal)
   - Move your mouse around to see the trail effect
   - **Note**: The effect only works on desktop (screen width > 1000px)

## 🎯 How It Works

### Core Animation System

1. **Mouse Tracking**: The app tracks mouse movement and interpolates position for smooth motion
2. **Image Creation**: When mouse moves beyond threshold (150px), new trail images are created
3. **Layered Reveal**: Each image is split into 10 horizontal strips that animate in with staggered delays
4. **Position Animation**: Images slide from interpolated to actual mouse position
5. **Cleanup**: Images automatically fade out and are removed after 1 second

### Key Configuration

```javascript
const config = {
  imageLifespan: 1000,        // How long images stay visible (ms)
  mouseThreshold: 150,        // Minimum mouse movement to trigger new image
  inDuration: 750,           // Animation in duration (ms)
  outDuration: 1000,         // Animation out duration (ms)
  staggerIn: 100,            // Delay between layer animations (ms)
  staggerOut: 25,            // Out animation stagger delay (ms)
  slideDuration: 1000,       // Position slide duration (ms)
  // ... easing curves
};
```

## 🏗️ Building for Production

### Local Build

```bash
npm run build
# or
yarn build
```

This creates a `dist/` folder with optimized production files.

### Preview Production Build

```bash
npm run preview
# or
yarn preview
```

## 🌐 Deployment

### Static Hosting (Recommended)

This project is perfect for static hosting services:

#### **Netlify**
1. Connect your repository to Netlify
2. Set build command: `npm run build`
3. Set publish directory: `dist`
4. Deploy automatically on git push

#### **Vercel**
1. Import your repository to Vercel
2. Framework preset: `Vite`
3. Build command: `npm run build`
4. Output directory: `dist`

#### **GitHub Pages**
1. Add to `package.json`:
   ```json
   {
     "scripts": {
       "deploy": "npm run build && gh-pages -d dist"
     }
   }
   ```
2. Install gh-pages: `npm install --save-dev gh-pages`
3. Run: `npm run deploy`

### Traditional Web Server

1. **Build the project**:
   ```bash
   npm run build
   ```

2. **Upload contents** of the `dist/` folder to your web server

3. **Configure server** to serve `index.html` for all routes (SPA routing)

#### **Apache Configuration**
```apache
<IfModule mod_rewrite.c>
  RewriteEngine On
  RewriteBase /
  RewriteRule ^index\.html$ - [L]
  RewriteCond %{REQUEST_FILENAME} !-f
  RewriteCond %{REQUEST_FILENAME} !-d
  RewriteRule . /index.html [L]
</IfModule>
```

#### **Nginx Configuration**
```nginx
location / {
  try_files $uri $uri/ /index.html;
}
```

## 📱 Browser Compatibility

- **Desktop**: Chrome 80+, Firefox 75+, Safari 13+, Edge 80+
- **Mobile**: Limited functionality (trail effect disabled on screens < 1000px)
- **Features**: CSS clip-path, requestAnimationFrame, ES6 modules

## 🎨 Customization

### Changing Images
1. Replace images in the `public/` folder
2. Update `trailImageCount` in `script.js` to match your image count
3. Ensure images follow the naming pattern: `img1.jpeg`, `img2.jpeg`, etc.

### Modifying Animation
1. Adjust values in the `config` object in `script.js`
2. Modify CSS animations in `styles.css`
3. Change colors, fonts, or layout as needed

### Adding New Features
- The modular structure makes it easy to extend
- Add new event listeners for different interactions
- Implement additional animation effects

## 🔧 Troubleshooting

### Common Issues

**Images not loading**
- Ensure all images are in the `public/` folder
- Check file names match the pattern in `script.js`
- Verify image formats are supported (JPEG, PNG, etc.)

**Animation not working**
- Check browser console for JavaScript errors
- Ensure screen width is > 1000px (desktop mode)
- Verify all dependencies are installed

**Performance issues**
- Reduce `trailImageCount` for better performance
- Increase `imageLifespan` to reduce image creation frequency
- Check for other resource-intensive processes

### Development Tips

- Use browser dev tools to inspect animation performance
- Monitor memory usage in Performance tab
- Test on different devices and screen sizes

## 📄 License

This project is licensed under the ISC License.

## 🙏 Credits

- **Original Concept**: Codegrid
- **Animation Techniques**: Advanced CSS and JavaScript
- **Performance Optimization**: RequestAnimationFrame and memory management

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

---

**Enjoy creating beautiful interactive experiences!** ✨
