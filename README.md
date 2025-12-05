# Home-by-you

A React-based augmented reality application for placing virtual furniture in real spaces using WebXR technology. 3D room decoration webapp.

## Features

- **AR Furniture Placement**: Place 9 different furniture items in your real space
- **Smart Suggestions**: AI-powered recommendations for complementary furniture
- **Mobile Optimized**: Touch controls and responsive design for mobile devices
- **Interactive Guide**: Step-by-step tutorial for new users
- **Collision Detection**: Prevents furniture overlap with 30cm minimum spacing
- **Modern UI**: Beautiful gradient design with smooth animations

## Deployment Options

### Option 1: Netlify (Recommended)

1. **Build the project:**
   ```bash
   npm run build
   ```

2. **Deploy to Netlify:**
   - Go to [netlify.com](https://netlify.com) and sign up/login
   - Drag and drop the `build` folder to Netlify's deploy area
   - Your app will be live with HTTPS automatically

3. **Alternative - Git deployment:**
   - Push your code to GitHub
   - Connect your GitHub repo to Netlify
   - Netlify will auto-deploy on every push

### Option 2: Vercel

1. **Install Vercel CLI:**
   ```bash
   npm i -g vercel
   ```

2. **Deploy:**
   ```bash
   npm run build
   vercel --prod
   ```

### Option 3: GitHub Pages

1. **Install gh-pages:**
   ```bash
   npm install --save-dev gh-pages
   ```

2. **Add to package.json:**
   ```json
   {
     "homepage": "https://yourusername.github.io/webar-furniture-app",
     "scripts": {
       "predeploy": "npm run build",
       "deploy": "gh-pages -d build"
     }
   }
   ```

3. **Deploy:**
   ```bash
   npm run deploy
   ```

### Option 4: Firebase Hosting

1. **Install Firebase CLI:**
   ```bash
   npm install -g firebase-tools
   ```

2. **Initialize and deploy:**
   ```bash
   firebase login
   firebase init hosting
   npm run build
   firebase deploy
   ```

## Requirements for WebXR

- **HTTPS**: Required for WebXR to work (all deployment options provide this)
- **Modern Browser**: Chrome/Edge on Android, Safari on iOS 12+
- **Camera Permissions**: Users must allow camera access for AR functionality

## Local Development

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Start development server:**
   ```bash
   npm start
   ```

3. **Access via HTTPS (for WebXR testing):**
   ```bash
   npx ngrok http 3000
   ```

## Browser Compatibility

- Chrome/Edge on Android (recommended)
- Safari on iOS 12+
- Desktop browsers (WebXR not supported)

## Usage Instructions

1. **Allow camera permissions** when prompted
2. **Complete the tutorial** or skip if experienced
3. **Select furniture** from the bottom panel
4. **Point camera** at a flat surface
5. **Tap to place** when blue circle appears
6. **Follow smart suggestions** for optimal room layout

## Technical Stack

- **Frontend**: React 18
- **3D Graphics**: Three.js
- **AR Technology**: WebXR API
- **Styling**: CSS3 with modern features
- **Build Tool**: Create React App

## File Structure

```
src/
├── App.js          # Main application component
├── App.css         # Styling and responsive design
├── index.js        # React entry point
public/
├── *.glb           # 3D furniture models
├── *.png           # Furniture thumbnails
└── index.html      # HTML template
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test on mobile devices
5. Submit a pull request

## License

MIT License - feel free to use this project for learning and development.

---

**Note**: This app requires a mobile device with WebXR support for the full AR experience.
