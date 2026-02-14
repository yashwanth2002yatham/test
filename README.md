# 🚀 Yashwanth Reddy Yatham - Portfolio Website

A stunning, modern portfolio website featuring glassmorphism design aesthetics, built to showcase professional experience, projects, and skills as an Associate Product Manager.

![Portfolio Preview](https://img.shields.io/badge/Status-Production%20Ready-success)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

## ✨ Features

### 🎨 Design
- **Glassmorphism Aesthetic**: Translucent glass-like panels with blur effects
- **Elegant Typography**: Playfair Display (serif) paired with Commissioner (sans-serif)
- **Smooth Animations**: Fade-in effects, hover transitions, and micro-interactions
- **Responsive Design**: Optimized for desktop, tablet, and mobile devices
- **Dark Theme**: Modern dark color scheme with gradient accents

### 📱 Sections
- **Hero**: Eye-catching introduction with key metrics and CTAs
- **About**: Professional summary with highlighted strengths
- **Experience**: Timeline view of work history with achievements
- **Projects**: Featured case studies with impact metrics
- **Skills**: Interactive skill bars and tool showcase
- **Education**: Academic background and certifications
- **Contact**: Contact form with direct email integration

### ⚡ Performance
- Pure HTML/CSS/JavaScript - no frameworks required
- Optimized for fast loading
- Intersection Observer for scroll animations
- Debounced scroll handlers for smooth performance

## 📦 File Structure

```
portfolio/
├── index.html          # Main HTML file
├── styles.css          # Complete CSS styling
├── script.js           # Interactive JavaScript
└── README.md           # This file
```

## 🚀 Quick Start

### Option 1: Open Locally

1. **Download Files**
   - Save `index.html`, `styles.css`, and `script.js` in the same folder

2. **Open in Browser**
   - Double-click `index.html` or
   - Right-click → Open with → Your preferred browser

### Option 2: Deploy to GitHub Pages

1. **Create Repository**
   ```bash
   # Create a new repository on GitHub
   # Name it: yourusername.github.io (for personal site)
   # Or any name for a project site
   ```

2. **Upload Files**
   ```bash
   git init
   git add index.html styles.css script.js README.md
   git commit -m "Initial commit: Portfolio website"
   git branch -M main
   git remote add origin https://github.com/yourusername/your-repo-name.git
   git push -u origin main
   ```

3. **Enable GitHub Pages**
   - Go to repository Settings → Pages
   - Source: Deploy from branch `main`
   - Folder: `/ (root)`
   - Click Save

4. **Access Your Site**
   - Your site will be live at: `https://yourusername.github.io/your-repo-name/`
   - For personal site: `https://yourusername.github.io/`

### Option 3: Deploy to Netlify

1. **Create Account** at [netlify.com](https://netlify.com)

2. **Drag and Drop**
   - Drag your project folder to Netlify's deploy zone
   - Site will be live in seconds

3. **Custom Domain** (Optional)
   - Go to Domain settings
   - Add your custom domain
   - Update DNS records as instructed

### Option 4: Deploy to Vercel

1. **Install Vercel CLI**
   ```bash
   npm install -g vercel
   ```

2. **Deploy**
   ```bash
   cd your-portfolio-folder
   vercel
   ```

3. **Follow Prompts** to complete deployment

## 🎨 Customization Guide

### 1. Personal Information

**Contact Details** (`index.html` - Multiple Locations)
```html
<!-- Update in Hero section -->
<h1>Your Name</h1>
<p>Your Title</p>

<!-- Update in Contact section -->
<a href="mailto:your.email@example.com">your.email@example.com</a>
<a href="tel:+1234567890">+1 234 567 890</a>

<!-- Update social links -->
<a href="https://linkedin.com/in/yourprofile">LinkedIn</a>
<a href="https://github.com/yourusername">GitHub</a>
```

**Professional Summary** (`index.html` - About Section)
```html
<section id="about">
    <p class="about-intro">
        Replace with your professional summary...
    </p>
</section>
```

### 2. Colors & Branding

**Color Scheme** (`styles.css` - CSS Variables)
```css
:root {
    /* Primary color - Change to your brand color */
    --color-primary: #2563eb;        /* Main blue */
    --color-primary-light: #3b82f6;  /* Lighter shade */
    --color-primary-dark: #1e40af;   /* Darker shade */
    
    /* Accent color */
    --color-accent: #8b5cf6;         /* Purple accent */
    
    /* Background colors */
    --color-bg-start: #0f172a;       /* Dark slate */
    --color-bg-mid: #1e293b;
    --color-bg-end: #334155;
}
```

**Example: Change to Green Theme**
```css
:root {
    --color-primary: #10b981;        /* Emerald green */
    --color-primary-light: #34d399;
    --color-primary-dark: #059669;
    --color-accent: #6366f1;         /* Indigo accent */
}
```

### 3. Typography

**Font Families** (`styles.css` - CSS Variables)
```css
:root {
    /* Display font for headings */
    --font-display: 'Playfair Display', serif;
    
    /* Body font for content */
    --font-body: 'Commissioner', sans-serif;
}
```

**Change Fonts** (`index.html` - Head Section)
```html
<!-- Replace Google Fonts link -->
<link href="https://fonts.googleapis.com/css2?family=Your+Font:wght@400;600;700&display=swap" rel="stylesheet">
```

### 4. Content Updates

**Experience** (`index.html` - Experience Section)
```html
<div class="timeline-item glass">
    <h3 class="timeline-title">Your Job Title</h3>
    <p class="timeline-company">Company Name</p>
    <span class="timeline-date">Start Date – End Date</span>
    <ul class="timeline-achievements">
        <li>Your achievement 1</li>
        <li>Your achievement 2</li>
    </ul>
</div>
```

**Projects** (`index.html` - Projects Section)
```html
<div class="project-card glass">
    <div class="project-icon">
        <i class="fas fa-your-icon"></i>
    </div>
    <h3 class="project-title">Project Name</h3>
    <p class="project-description">Project description...</p>
    <div class="project-impact">
        <div class="impact-metric">
            <span class="metric-value">Your Metric</span>
        </div>
    </div>
</div>
```

**Skills** (`index.html` - Skills Section)
```html
<div class="skill-item">
    <span class="skill-name">Skill Name</span>
    <div class="skill-bar">
        <!-- Adjust width percentage (0-100%) -->
        <div class="skill-progress" style="width: 90%;"></div>
    </div>
</div>
```

### 5. Adding Your Photo

**Replace Placeholder** (`index.html` - About Section)
```html
<!-- Current placeholder -->
<div class="about-image-placeholder">
    <i class="fas fa-user"></i>
</div>

<!-- Replace with your image -->
<img src="your-photo.jpg" alt="Your Name" style="width: 100%; border-radius: 1rem;">
```

**Recommended Image Specs**
- Format: JPG or PNG
- Size: 500x500px minimum
- Aspect Ratio: 1:1 (square)
- File Size: Under 200KB for fast loading

### 6. Favicon

**Add Custom Favicon** (`index.html` - Head Section)
```html
<head>
    <!-- Add these lines -->
    <link rel="icon" type="image/png" sizes="32x32" href="favicon-32x32.png">
    <link rel="icon" type="image/png" sizes="16x16" href="favicon-16x16.png">
    <link rel="apple-touch-icon" sizes="180x180" href="apple-touch-icon.png">
</head>
```

**Create Favicons**
- Use [favicon.io](https://favicon.io/) to generate from text or image
- Place generated files in your root folder

## 🔧 Advanced Customization

### Add Google Analytics

**Track Visitors** (`index.html` - Head Section)
```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

### SEO Optimization

**Meta Tags** (`index.html` - Head Section)
```html
<meta name="description" content="Your professional description">
<meta name="keywords" content="Your, Keywords, Here">
<meta property="og:title" content="Your Name | Portfolio">
<meta property="og:description" content="Your description">
<meta property="og:image" content="https://yoursite.com/preview-image.jpg">
<meta property="og:url" content="https://yoursite.com">
<meta name="twitter:card" content="summary_large_image">
```

### Custom Domain Setup

**GitHub Pages with Custom Domain**

1. **Add CNAME file** in repository root:
   ```
   yourdomain.com
   ```

2. **Update DNS Records** (at your domain registrar):
   ```
   Type    Name    Value
   A       @       185.199.108.153
   A       @       185.199.109.153
   A       @       185.199.110.153
   A       @       185.199.111.153
   CNAME   www     yourusername.github.io
   ```

3. **Enable HTTPS** in GitHub Pages settings

### Performance Optimization

**Minify CSS/JS** (for production)
```bash
# Install minifier
npm install -g minify

# Minify files
minify styles.css > styles.min.css
minify script.js > script.min.js

# Update HTML references
<link rel="stylesheet" href="styles.min.css">
<script src="script.min.js"></script>
```

**Image Optimization**
- Use [TinyPNG](https://tinypng.com/) to compress images
- Convert to WebP format for smaller file sizes
- Use lazy loading for images below the fold

## 🎯 Browser Support

- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+
- ✅ Opera 76+

**Features requiring modern browsers:**
- CSS backdrop-filter (glassmorphism)
- CSS Grid & Flexbox
- IntersectionObserver API
- CSS Custom Properties

## 📱 Responsive Breakpoints

```css
Desktop:  1200px+ (default)
Laptop:   1024px - 1199px
Tablet:   768px - 1023px
Mobile:   320px - 767px
```

## 🐛 Troubleshooting

### Issue: Fonts not loading
**Solution**: Check internet connection, fonts load from Google Fonts CDN

### Issue: Icons not showing
**Solution**: Verify Font Awesome CDN link in `<head>` section

### Issue: Contact form not working
**Solution**: Form uses mailto: protocol - ensure default email client is configured

### Issue: Animations not smooth on mobile
**Solution**: Consider reducing animation complexity in CSS media queries

### Issue: Glass effect not visible
**Solution**: Ensure browser supports backdrop-filter CSS property

## 📄 License

This portfolio template is open source. Feel free to use it for your own portfolio with attribution.

**Attribution**:
```html
<!-- Add to footer -->
<p>Design inspired by glassmorphism aesthetics</p>
```

## 🤝 Contributing

Found a bug or have a suggestion? Feel free to:
1. Open an issue
2. Submit a pull request
3. Share your improvements

## 📞 Support

For questions or support:
- **Email**: yashwanth2002yatham@gmail.com
- **LinkedIn**: [Yashwanth Reddy Yatham](https://linkedin.com/in/yashwanth-reddy-yatham/)

## 🎉 Credits

- **Design**: Glassmorphism aesthetic inspired by modern UI trends
- **Fonts**: Google Fonts (Playfair Display, Commissioner)
- **Icons**: Font Awesome 6.5.1
- **Animations**: Custom CSS keyframe animations

## 📚 Resources

### Design Inspiration
- [Glassmorphism Generator](https://glassmorphism.com/)
- [Coolors - Color Palette Generator](https://coolors.co/)
- [Unsplash - Free Images](https://unsplash.com/)

### Development Tools
- [Can I Use - Browser Support](https://caniuse.com/)
- [CSS Tricks - Reference Guide](https://css-tricks.com/)
- [MDN Web Docs](https://developer.mozilla.org/)

### Hosting Platforms
- [GitHub Pages](https://pages.github.com/)
- [Netlify](https://netlify.com/)
- [Vercel](https://vercel.com/)
- [Cloudflare Pages](https://pages.cloudflare.com/)

## 🔄 Version History

**v1.0.0** (Current)
- Initial release
- Glassmorphism design
- Full responsive layout
- Interactive animations
- Contact form integration

---

**Made with ❤️ by Yashwanth Reddy Yatham**

*Last Updated: February 2025*
