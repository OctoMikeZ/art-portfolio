# Artist Portfolio Website

A clean, minimal single-page portfolio website designed to showcase artwork and accept commission inquiries.

## Features

- **Single-page design** with smooth scrolling navigation
- **Responsive layout** that works on all devices
- **Portfolio gallery** with hover effects and grid layout
- **Commission form** integrated with Netlify Forms (no backend needed)
- **Contact section** with quick contact form
- **Mobile-friendly** with hamburger menu
- **Minimal design** that puts focus on the artwork

## Project Structure

```
art-portfolio/
├── index.html          # Main HTML file
├── styles.css          # All styles and responsive design
├── script.js           # JavaScript for interactions
├── images/
│   ├── portfolio/      # Place your artwork images here
│   └── artist-photo.jpg # Your profile photo
└── README.md
```

## Color Palette

The design uses a warm, minimal palette that won't compete with your artwork:

- **Primary (Charcoal):** `#2c2c2c`
- **Secondary (Warm Taupe):** `#8b7355`
- **Accent (Muted Gold):** `#a67c52`
- **Background (Off-white):** `#f8f7f5`
- **Text:** `#4a4a4a`

## Setup Instructions

### 1. Add Your Content

1. **Update personal information** in `index.html`:
   - Replace "Artist Name" with your name
   - Update the hero section text
   - Add your biography in the About section
   - Update contact information and social media links

2. **Add your images**:
   - Place your artwork in `images/portfolio/` folder
   - Name them `artwork-1.jpg`, `artwork-2.jpg`, etc.
   - Add your profile photo as `images/artist-photo.jpg`
   - Update the `alt` attributes and overlay text in the HTML

3. **Customize the forms**:
   - Modify commission types in the dropdown menu
   - Adjust form fields to match your needs

### 2. Deploy to Netlify

#### Option A: Drag and Drop (Easiest)

1. Go to [Netlify](https://www.netlify.com/)
2. Sign up or log in
3. Drag and drop your entire project folder
4. Your site is live!

#### Option B: Connect to Git

1. Push your code to GitHub
2. Go to Netlify and click "New site from Git"
3. Connect your repository
4. Deploy settings:
   - Build command: (leave empty)
   - Publish directory: (leave empty or use `.`)
5. Click "Deploy site"

### 3. Enable Netlify Forms

Netlify Forms are already configured in the HTML! Once deployed to Netlify:

1. Go to your site's dashboard
2. Navigate to "Forms" section
3. You'll see "commission" and "contact" forms listed
4. Form submissions will appear here and can be sent to your email

**Important:** Forms will only work when deployed to Netlify, not on localhost.

### 4. Custom Domain (Optional)

1. In Netlify dashboard, go to "Domain settings"
2. Add your custom domain
3. Follow the DNS configuration instructions

## Deploy to GitHub Pages (Alternative)

1. Create a GitHub repository
2. Push your code
3. Go to repository Settings > Pages
4. Select your branch and root folder
5. Your site will be live at `https://yourusername.github.io/repository-name`

**Note:** Netlify Forms won't work on GitHub Pages. You'll need to use a different form service like Formspree or integrate a backend solution.

## Customization Tips

### Changing Colors

Edit the CSS variables in `styles.css`:

```css
:root {
    --color-primary: #2c2c2c;
    --color-secondary: #8b7355;
    --color-accent: #a67c52;
    /* ... etc */
}
```

### Adding More Gallery Items

In `index.html`, duplicate a gallery item block:

```html
<div class="gallery-item">
    <img src="images/portfolio/artwork-X.jpg" alt="Artwork X" loading="lazy">
    <div class="gallery-overlay">
        <h3>Artwork Title</h3>
        <p>Medium, Year</p>
    </div>
</div>
```

### Modifying Sections

Each section has a clear structure. You can:
- Reorder sections by moving the entire `<section>` block
- Remove sections you don't need
- Update the navigation links accordingly

## Image Recommendations

For best results:
- **Portfolio images:** 1200x1200px (square aspect ratio)
- **Artist photo:** 800x800px minimum
- **Format:** JPG for photos, PNG for images with transparency
- **Optimization:** Compress images before uploading (use TinyPNG or similar)

## Browser Support

Works on all modern browsers:
- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance Features

- Lazy loading images
- Smooth scroll behavior
- CSS animations with hardware acceleration
- Intersection Observer for efficient scroll detection
- Debounced scroll events

## Accessibility

- Semantic HTML5 elements
- Proper heading hierarchy
- Alt text for images (update with your descriptions)
- Focus states for keyboard navigation
- ARIA labels where appropriate

## Need Help?

Common issues and solutions:

**Forms not working?**
- Make sure you're testing on Netlify, not localhost
- Check that `data-netlify="true"` is present on form elements

**Images not showing?**
- Check file paths are correct
- Ensure images are in the `images/` folder
- Verify file extensions match (.jpg vs .jpeg)

**Mobile menu not working?**
- Check that `script.js` is loaded
- Open browser console for any JavaScript errors

## License

Feel free to use this template for your portfolio. No attribution required.

## Credits

Built with vanilla HTML, CSS, and JavaScript. No frameworks, no dependencies, just clean code.