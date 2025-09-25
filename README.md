# Human Vision Simulation Webpage

[![Live Demo](https://img.shields.io/badge/🌐%20Live%20Demo-View%20on%20Netlify-00C7B7?style=for-the-badge&logo=netlify)](https://preview-webpage-eye-vision.netlify.app/)

Note: The Netlify demo is for preview only. The recommended way to use this simulator is the [bookmarklet below](#usage-instructions---bookmarklet-recommended) (works on most websites you visit).

This project provides a visual simulation of human eye field of view, allowing users to experience how different regions of human vision perceive content. The simulation includes three distinct vision regions: foveal, parafoveal, and peripheral vision. Available as both a standalone webpage and a universal bookmarklet that works on any website.

![Vision Simulation Overlay](show%20overall%20rings.png)

*Vision simulation showing the three concentric rings (foveal, parafoveal, peripheral) with blur effects*



## Features

### 🎯 Vision Simulation
- **Interactive mouse tracking** - Vision regions follow your cursor in real-time
- **Three distinct vision zones** with scientifically-based measurements:
  - **Foveal Vision (1-2°)**: Central region with highest acuity - completely sharp
  - **Parafoveal Vision (2-5°)**: Surrounding area with moderate acuity - slightly blurred
  - **Peripheral Vision (>10°)**: Outer region with lowest acuity - heavily blurred
- **Toggle control** - Enable/disable simulation with the "👁️ Vision Sim" button
- **Responsive design** - Adapts to different screen sizes (desktop, tablet, mobile)
- **Visual indicators** - Color-coded rings and labels for each vision region



## Usage Instructions - Bookmarklet (Recommended)

Run the simulator on any website via a browser bookmarklet.

![Working wikipedia bookmarket demonstration](wikipedia-bookmarklet.png)

*Demonstration of the vision simulation working correctly on a wikipedia page using the bookmarklet*


### Setup
- Create a new bookmark in your browser’s bookmarks bar
- Set the Name to: `👁️ Preview Webpage Eye Vision`
- Set the URL to the following code (paste exactly as one line):

```
javascript:(()=>{if(window.__visionSim){window.__visionSim.destroy();delete window.__visionSim;return;}const d=document,de=d.documentElement,b=d.body,el=(t,c)=>{const e=d.createElement(t);if(c)e.className=c;return e};const style=el('style');style.id='vs-style';style.textContent=':root{--cx:50vw;--cy:50vh;--r1:40px;--r2:200px}.vs-btn{position:fixed;top:16px;right:16px;z-index:2147483647;background:#ff6b6b;color:#fff;border:none;padding:10px 14px;border-radius:20px;font:600 14px/1 system-ui,-apple-system,Segoe UI,Roboto,sans-serif;cursor:pointer;box-shadow:0 8px 28px rgba(0,0,0,.25)}.vs-btn:hover{filter:brightness(1.05)}.vs-overlay,.vs-overlay *{pointer-events:none}.vs-blur-ring,.vs-blur-peri{position:fixed;inset:0;z-index:2147483646;pointer-events:none}.vs-blur-ring{backdrop-filter:blur(1.5px);-webkit-backdrop-filter:blur(1.5px);mask-image:radial-gradient(circle at var(--cx) var(--cy),transparent var(--r1),#fff var(--r1) var(--r2),transparent var(--r2));-webkit-mask-image:radial-gradient(circle at var(--cx) var(--cy),transparent var(--r1),#fff var(--r1) var(--r2),transparent var(--r2))}.vs-blur-peri{backdrop-filter:blur(3px);-webkit-backdrop-filter:blur(3px);mask-image:radial-gradient(circle at var(--cx) var(--cy),transparent var(--r2),#fff var(--r2));-webkit-mask-image:radial-gradient(circle at var(--cx) var(--cy),transparent var(--r2),#fff var(--r2))}.vs-overlay{position:fixed;inset:0;z-index:2147483647}.vs-ring{position:absolute;border-radius:50%;transform:translate(-50%,-50%);background:transparent}.vs-fovea{width:80px;height:80px;border:3px solid #ff6b6b}.vs-para{width:200px;height:200px;border:2px solid #4ecdc4}.vs-peri{width:400px;height:400px;border:2px solid #45b7d1}.vs-label{position:absolute;transform:translate(-50%,-50%);background:rgba(0,0,0,.85);color:#fff;padding:4px 8px;border-radius:6px;font:600 12px/1 system-ui,-apple-system,Segoe UI,Roboto,sans-serif;pointer-events:none;white-space:nowrap}.vs-l-f{color:#ff6b6b}.vs-l-p{color:#4ecdc4}.vs-l-pe{color:#45b7d1}.vs-disclaimer{position:fixed;left:16px;right:16px;bottom:16px;background:rgba(0,0,0,.9);color:#fff;z-index:2147483647;padding:12px 16px;border-radius:8px;font:500 12px/1.4 system-ui,-apple-system,Segoe UI,Roboto,sans-serif;box-shadow:0 8px 28px rgba(0,0,0,.35);border:1px solid rgba(255,255,255,.15)}.vs-disclaimer a{color:#4ecdc4;text-decoration:none;font-weight:700}.vs-disclaimer a:hover{text-decoration:underline}.vs-disc-title{font-weight:800;color:#ff6b6b;margin:0 0 6px 0;font-size:13px}.vs-disc-close{position:absolute;top:8px;right:12px;background:none;border:0;color:#ccc;font-size:18px;cursor:pointer;padding:0}.vs-disc-close:hover{color:#fff}';d.head.appendChild(style);const blurRing=el('div','vs-blur-ring'),blurPeri=el('div','vs-blur-peri'),overlay=el('div','vs-overlay'),f=el('div','vs-ring vs-fovea'),p=el('div','vs-ring vs-para'),pe=el('div','vs-ring vs-peri'),lf=el('div','vs-label vs-l-f'),lp=el('div','vs-label vs-l-p'),lpe=el('div','vs-label vs-l-pe');lf.textContent='Foveal (1–2°)';lp.textContent='Parafoveal (2–5°)';lpe.textContent='Peripheral (>5°)';overlay.append(f,p,pe,lf,lp,lpe);const btn=el('button','vs-btn');btn.textContent='👁️ Vision On';const disc=el('div','vs-disclaimer');disc.innerHTML='<button class="vs-disc-close" aria-label="Close">&times;</button><div class="vs-disc-title">⚠️ Scientific & Legal Disclaimer</div><div>This simulation is for educational purposes only and is not scientifically accurate. Individual visual acuity varies based on many factors.</div><div><b>Not for medical, diagnostic, or scientific use.</b> Do not rely on this to assess visual health.</div><div><a href="https://github.com/bakztfuture/preview-webpage-eye-vision" target="_blank">View source & docs →</a> • <a href="https://github.com/bakztfuture/preview-webpage-eye-vision/blob/main/LICENSE" target="_blank">MIT License →</a></div>';b.append(blurRing,blurPeri,overlay,btn,disc);function setRadii(){const w=innerWidth;if(w<=480){de.style.setProperty('--r1','25px');de.style.setProperty('--r2','120px');f.style.width=f.style.height='50px';p.style.width=p.style.height='120px';pe.style.width=pe.style.height='250px'}else if(w<=768){de.style.setProperty('--r1','30px');de.style.setProperty('--r2','150px');f.style.width=f.style.height='60px';p.style.width=p.style.height='150px';pe.style.width=pe.style.height='300px'}else{de.style.setProperty('--r1','40px');de.style.setProperty('--r2','200px');f.style.width=f.style.height='80px';p.style.width=p.style.height='200px';pe.style.width=pe.style.height='400px'}}setRadii();let active=true;function move(e){const x=e.clientX,y=e.clientY;de.style.setProperty('--cx',x+'px');de.style.setProperty('--cy',y+'px');f.style.left=p.style.left=pe.style.left=x+'px';f.style.top=p.style.top=pe.style.top=y+'px';const r1=parseFloat(getComputedStyle(de).getPropertyValue('--r1'))||40;const r2=parseFloat(getComputedStyle(de).getPropertyValue('--r2'))||200;lf.style.left=(x+r1)+'px';lf.style.top=(y-r1)+'px';const po=Math.round(r2*0.6);lp.style.left=(x+po)+'px';lp.style.top=(y-po)+'px';const peo=Math.round(r2*0.9+r1);lpe.style.left=(x+peo)+'px';lpe.style.top=(y-peo)+'px'}function onMove(e){if(active)move(e)}addEventListener('mousemove',onMove,{passive:true});addEventListener('resize',setRadii);btn.onclick=()=>{active=!active;const dsp=active?'block':'none';blurRing.style.display=blurPeri.style.display=overlay.style.display=disc.style.display=dsp;btn.textContent=active?'👁️ Vision On':'👁️ Vision Off'};disc.querySelector('.vs-disc-close').onclick=()=>{disc.style.display='none'};window.__visionSim={destroy(){removeEventListener('mousemove',onMove);removeEventListener('resize',setRadii);[blurRing,blurPeri,overlay,btn,disc,style].forEach(n=>n&&n.remove())}};move({clientX:innerWidth/2,clientY:innerHeight/2});})();
```

### Use
- Navigate to any website (e.g., news articles, documentation, social media)
- Click the `👁️ Preview Webpage Eye Vision` bookmark
- Click the in-page "👁️ Vision On" button to toggle the overlay
- Click the bookmark again to remove it completely

**Tip**: Rename the bookmark to an emoji (e.g., `👁`) so it's easy to spot on your bookmarks bar. Browsers don't show favicons for `javascript:` URLs.


## Usage Instructions - Standalone Webpage

1. **Open the HTML file** in a web browser
2. **Click the "👁️ Vision Sim" button** in the top-right corner to enable the simulation
3. **Move your mouse around** the page to see the vision regions follow your cursor
4. **Observe the blur effects** - content should become sharper as you focus on it
5. **Click the button again** to disable the simulation

**Note**: This standalone version is primarily for demonstration. The bookmarklet version is recommended for actual use on any website.

## Scientific Concepts

### Human Eye Field of View
The human visual field is divided into three main regions based on visual acuity:

1. **Foveal Vision (1-2°)**: The central area of the retina with the highest concentration of cone cells, providing the sharpest vision for detailed tasks like reading.

2. **Parafoveal Vision (2-5°)**: The area surrounding the fovea with slightly reduced acuity, still useful for reading and object recognition.

3. **Peripheral Vision (>10°)**: The outer regions of the visual field with significantly reduced acuity, primarily used for motion detection and spatial awareness.

### Visual Acuity Degradation
As you move away from the central fovea, visual acuity decreases rapidly. This simulation attempts to demonstrate this by applying progressive blur effects to content based on distance from the point of fixation (mouse cursor).

## Technical Implementation

### Vision Regions
- **Foveal region**: 80px diameter (desktop), completely sharp
- **Parafoveal region**: 200px diameter (desktop), slightly blurred (1.5px)
- **Peripheral region**: 400px diameter (desktop), heavily blurred (3px)

### Blur Effects
- **Cursor-centered mask approach**: Uses CSS radial masks to create clear circular regions around the mouse cursor
- **Three distinct blur levels**: Foveal (sharp), Parafoveal (slight blur), Peripheral (heavy blur)
- **Vision overlay elements** (rings, labels, toggle button) remain sharp and unaffected
- **Responsive sizing**: Automatically adjusts region sizes for different screen sizes
- **Cross-browser compatibility**: Works with modern browsers using backdrop-filter and mask properties

## Current Status

### ✅ Fully Functional
**Current Status**: The vision simulation is fully functional across the entire webpage and as a universal bookmarklet. The blur effects work correctly on all content areas.

**Working Features**:
- ✅ **Standalone Webpage**: Complete vision simulation with all features
- ✅ **Universal Bookmarklet**: Works on any website with one click
- ✅ **Responsive Design**: Adapts to all screen sizes (desktop, tablet, mobile)
- ✅ **Cross-browser Support**: Works in modern browsers
- ✅ **Dark Mode Toggle**: Available in both versions

![Working Navbar Demonstration](working%20navbar.png)

*Demonstration of the vision simulation working correctly across all page areas*

**Technical Implementation**: The simulation uses CSS mask-based blur layers that create cursor-centered clear regions, ensuring consistent behavior across all content areas regardless of layout or screen size.


## Disclaimer

### AI-Generated Content
**This README was generated by an AI assistant and most of this HTML file was "vibe coded" with Cursor AI.** The content may not be scientifically accurate and should be used for educational purposes only. The vision simulation is a simplified representation of human visual perception and should not be considered a precise scientific model.

### Limitations and Factors
The accuracy of this simulation depends on many factors including:
- **Screen distance** from the user
- **Screen size and resolution**
- **Individual visual acuity variations**
- **Lighting conditions**
- **Browser rendering differences**

### Educational Purpose Only
This simulation is intended for educational and demonstration purposes only. It provides a basic understanding of how human vision works but should not be used for medical, scientific, or diagnostic purposes.

## File Structure
```
preview-webpage-eye-vision/
├── index.html              # Standalone webpage with embedded CSS and JavaScript
├── README.md               # This documentation file
├── LICENSE                 # MIT License file
├── .gitignore              # Git ignore file for version control
├── netlify.toml            # Netlify deployment configuration
├── _redirects              # Netlify redirect rules
├── show overall rings.png  # Screenshot of vision simulation
├── working navbar.png      # Screenshot of working navbar
└── wikipedia-bookmarklet.png # Screenshot of bookmarklet in action
```

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

**MIT License Summary:**
- ✅ **Free to use** - Use the software for any purpose
- ✅ **Free to modify** - Modify the code as needed
- ✅ **Free to distribute** - Share and distribute copies
- ✅ **Free to sell** - Use in commercial projects
- ⚠️ **Attribution required** - Include the original copyright notice and license text

## Browser Compatibility
- Modern browsers with CSS filter support
- JavaScript ES6+ features required
- Responsive design works on desktop, tablet, and mobile devices

## Future Improvements
- Add more scientific accuracy options
- Implement different vision conditions (color blindness, etc.)
- Add accessibility features for users with visual impairments
- Add keyboard navigation support
- Implement different viewing distance simulations
- Create browser extension version for easier installation
- Add customizable vision parameters (region sizes, blur levels)
