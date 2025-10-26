# Portfolio Website

A modern, responsive portfolio website for showcasing projects and personal information. Built with HTML5, CSS3, and JavaScript.

## Features

- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **Modern UI/UX**: Clean, professional design with smooth animations
- **Interactive Elements**: Hover effects, smooth scrolling, and dynamic navigation
- **Project Showcase**: Grid layout for displaying projects with technology tags
- **Contact Form**: Functional contact form with validation
- **Mobile Navigation**: Hamburger menu for mobile devices
- **Smooth Animations**: CSS animations and JavaScript interactions

## File Structure

```
portfolio-website/
├── index.html          # Main HTML file
├── styles.css          # CSS styles and responsive design
├── script.js           # JavaScript functionality
└── README.md           # This file
```

## Customization Guide

### Personal Information

1. **Name and Title**: Update the hero section in `index.html`
   ```html
   <h1 class="hero-title">
       Hi, I'm <span class="highlight">Your Name</span>
   </h1>
   <p class="hero-subtitle">
       Your Title Here
   </p>
   ```

2. **About Section**: Modify the about content in `index.html`
   ```html
   <div class="about-text">
       <h3>Your Heading</h3>
       <p>Your description...</p>
   </div>
   ```

3. **Skills**: Update the skill tags in `index.html`
   ```html
   <div class="skill-tags">
       <span class="skill-tag">Your Skill 1</span>
       <span class="skill-tag">Your Skill 2</span>
       <!-- Add more skills -->
   </div>
   ```

### Projects

1. **Add New Projects**: Copy the project card structure in `index.html`
   ```html
   <div class="project-card">
       <div class="project-image">
           <div class="project-placeholder">
               <i class="fas fa-icon-name"></i>
           </div>
           <div class="project-overlay">
               <div class="project-links">
                   <a href="your-live-link" class="project-link">
                       <i class="fas fa-external-link-alt"></i>
                   </a>
                   <a href="your-github-link" class="project-link">
                       <i class="fab fa-github"></i>
                   </a>
               </div>
           </div>
       </div>
       <div class="project-content">
           <h3>Project Title</h3>
           <p>Project description...</p>
           <div class="project-tech">
               <span class="tech-tag">Technology 1</span>
               <span class="tech-tag">Technology 2</span>
           </div>
       </div>
   </div>
   ```

2. **Update Project Links**: Replace the `#` placeholders with actual URLs

### Contact Information

1. **Contact Details**: Update contact information in `index.html`
   ```html
   <div class="contact-item">
       <i class="fas fa-envelope"></i>
       <span>your.email@example.com</span>
   </div>
   ```

2. **Social Links**: Update social media links
   ```html
   <div class="social-links-large">
       <a href="your-github-url" class="social-link">
           <i class="fab fa-github"></i>
       </a>
       <a href="your-linkedin-url" class="social-link">
           <i class="fab fa-linkedin"></i>
       </a>
   </div>
   ```

### Styling

1. **Colors**: Update the color scheme in `styles.css`
   - Primary color: `#6366f1` (used for buttons, links)
   - Accent color: `#fbbf24` (used for highlights)
   - Background: `#ffffff` and `#f9fafb`

2. **Fonts**: The website uses Google Fonts (Inter). To change fonts, update the link in `index.html` and the font-family in `styles.css`

### Images

To add your own profile image:
1. Replace the Font Awesome user icon in the profile card
2. Add your image file to the project folder
3. Update the CSS to use your image:
   ```css
   .profile-image {
       background-image: url('your-image.jpg');
       background-size: cover;
       background-position: center;
   }
   ```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## Getting Started

1. Download or clone the files
2. Open `index.html` in your web browser
3. Customize the content as needed
4. Deploy to your preferred hosting service

## Deployment Options

- **GitHub Pages**: Free hosting for static websites
- **Netlify**: Easy deployment with drag-and-drop
- **Vercel**: Great for static sites with custom domains
- **Traditional Web Hosting**: Upload files via FTP

## Tips for Customization

1. **Keep it Simple**: Don't overcrowd the design
2. **Use High-Quality Images**: For project screenshots and profile photos
3. **Test on Mobile**: Always check how your site looks on mobile devices
4. **Update Regularly**: Keep your projects and information current
5. **SEO Optimization**: Add meta tags and descriptions for better search visibility

## Support

If you need help customizing your portfolio, consider:
- Checking the browser console for any JavaScript errors
- Validating your HTML and CSS
- Testing on different devices and browsers
- Using browser developer tools to debug issues

## License

This portfolio template is free to use and modify for personal and commercial projects.
