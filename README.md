# ProHome - Professional Home Maintenance Services Website

A modern, fully responsive home maintenance services website built with pure HTML, CSS, and JavaScript.

## 📋 Features

- **Responsive Design**: Mobile-first approach, works perfectly on all devices
- **Hero Section**: Eye-catching gradient background with compelling call-to-action
- **Services Showcase**: 8 different home maintenance services with descriptions
- **Why Choose Us**: 6 key benefits with numbered features
- **Team Section**: 4 expert team members with profiles and social links
- **Testimonials**: 4 customer reviews with star ratings
- **Process Section**: 4-step service process visualization
- **Newsletter Signup**: Email subscription form
- **Mobile Menu**: Hamburger navigation for mobile devices
- **Smooth Animations**: Scroll animations and hover effects
- **Counter Animation**: Animated statistics in hero section
- **Accessibility**: Semantic HTML and proper ARIA labels

## 🎨 Design

**Design Philosophy**: Professional Blue & Orange
- Professional blue primary color (#2563EB)
- Warm orange accents (#F97316)
- Clean, modern layout
- Sora display font for headlines
- Poppins sans-serif for body text
- Smooth transitions and animations

## 📁 File Structure

```
home-maintenance-html/
├── index.html          # Main HTML file
├── css/
│   └── styles.css      # All CSS styling
├── js/
│   └── script.js       # JavaScript functionality
└── README.md           # This file
```

## 🚀 Getting Started

1. **Extract the ZIP file** to your desired location
2. **Open `index.html`** in your web browser
3. That's it! The website is ready to use

### Local Server (Optional)

For better performance and to avoid CORS issues, run a local server:

**Using Python 3:**
```bash
python -m http.server 8000
```

**Using Node.js (with http-server):**
```bash
npx http-server
```

Then visit `http://localhost:8000` in your browser.

## 🔧 Customization

### Colors
Edit the CSS variables in `css/styles.css` (lines 1-20):
```css
:root {
    --primary: #2563EB;
    --secondary: #F97316;
    --accent: #06B6D4;
    /* ... more colors ... */
}
```

### Fonts
To change fonts, update the Google Fonts link in `index.html` and modify the `--font-display` and `--font-body` variables in `css/styles.css`.

### Content
Replace placeholder content with your actual information:
- Company name and description
- Service details and pricing
- Team member information and photos
- Customer testimonials
- Contact information

### Images
Replace the Unsplash image URLs with your own images:
- Hero section background
- Team member photos
- Service images

## 📱 Responsive Breakpoints

- **Mobile**: 0px - 480px
- **Tablet**: 481px - 768px
- **Desktop**: 769px+

## 🎯 Key Sections

### Header
- Fixed navigation with logo
- Desktop and mobile menus
- "Get Free Quote" call-to-action button
- Scroll effect styling

### Hero Section
- Large headline with subtitle
- Animated gradient shapes
- Two call-to-action buttons
- Statistics display with counter animation
- Full-screen height design

### Services
- 8 service cards with icons
- Service descriptions
- "Learn More" links
- Hover animations

### Why Choose Us
- 6 numbered benefit cards
- Left border accent
- Hover slide effect
- Professional styling

### Team
- 4 team member profiles
- Profile images
- Roles and bios
- Social media links
- Hover animations

### Testimonials
- 4 customer reviews
- Star ratings
- Customer names and service type
- Professional card design

### Process
- 4-step service process
- Numbered steps
- Arrow indicators
- Clear visual flow

### Footer
- Multiple link sections
- Social media links
- Newsletter subscription
- Contact information

## 🔗 External Resources

The website uses:
- **Font Awesome Icons**: For all icons (CDN)
- **Google Fonts**: Sora and Poppins fonts
- **Unsplash Images**: For team and service photos

## 📝 Browser Compatibility

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## ⚙️ JavaScript Features

- Mobile menu toggle with icon animation
- Header scroll effects
- Smooth scroll navigation
- Button click notifications
- Newsletter email validation
- Lazy image loading
- Scroll animations for cards
- Active nav link highlighting
- Counter animation for statistics
- Email validation

## 🎯 Performance Tips

1. **Optimize Images**: Replace Unsplash URLs with optimized local images
2. **Minify CSS/JS**: Use minification tools for production
3. **Lazy Loading**: Images are set up for lazy loading
4. **Caching**: Use browser caching for static assets
5. **CDN**: Consider using a CDN for font and icon files

## 📦 Deployment

To deploy this website:

### Static Hosting (Recommended):
- Netlify
- Vercel
- GitHub Pages
- AWS S3 + CloudFront

### Traditional Hosting:
- Upload files via FTP
- No server-side processing required
- Works on any web server

## 🛠️ Maintenance

- Update service information regularly
- Keep team member details current
- Monitor for broken image links
- Test on different devices and browsers
- Update external CDN links as needed
- Keep contact information accurate

## 📄 License

This website template is provided as-is for commercial and personal use.

## 🤝 Support

For questions or issues:
1. Check the code comments in HTML/CSS/JS files
2. Review the responsive design breakpoints
3. Test in different browsers
4. Verify all external resources are loading

## 🎉 Customization Ideas

- Add online booking system
- Implement service request form
- Add service pricing calculator
- Create before/after gallery
- Add blog section
- Implement customer portal
- Add payment processing
- Create mobile app
- Add live chat support
- Build admin dashboard

---

**Built with ❤️ for home maintenance professionals**

Last Updated: February 2026
