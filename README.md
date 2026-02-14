# Vishvoda College Website

Welcome to the official website of **Vishvoda College** - *Together towards Victory*

## Project Overview

This is a modern, responsive website for Vishvoda College featuring:
- Professional design with school branding
- Vision and Mission statements
- Memory/Gallery section showcasing college events
- Contact information and contact form
- Mobile-responsive layout
- Smooth navigation and animations

## Files Structure

```
Vishvoda College/
├── index.html       # Main HTML file with page structure
├── styles.css       # Stylesheet with responsive design
├── script.js        # JavaScript for interactivity
├── logo.png         # School logo (add your logo here)
└── README.md        # This file
```

## Features

### Navigation
- Sticky navigation bar with school logo and motto
- Smooth scrolling to different sections
- Responsive hamburger menu for mobile devices
- Active link highlighting based on scroll position

### Sections

1. **Hero Section**: Welcome message with call-to-action button
2. **About Us**: Brief introduction to the college
3. **Vision & Mission**: 
   - Vision statement highlighting institutional goals
   - Mission statement focusing on educational philosophy
4. **College Memories**: 
   - Grid layout of memorable college events
   - Multiple memory cards with dates
   - Hover animations for better interactivity
5. **Contact**: 
   - Contact information (address, phone, email)
   - Contact form for inquiries
6. **Footer**: Copyright, motto, and social media links

## Setup Instructions

### Step 1: Prepare Your Logo
1. Place your school logo image file named `logo.png` in the same directory as `index.html`
2. The logo should preferably be a square image (recommended: 200x200 pixels or larger)

### Step 2: Run the Website
1. Open the `index.html` file in any modern web browser
2. No server setup required - it's a static website
3. Alternatively, you can use a local server:
   - **Python**: `python -m http.server 8000` (Python 3) or `python -m SimpleHTTPServer 8000` (Python 2)
   - **Node.js**: Install `http-server` package and run `http-server`

### Step 3: Customize Content
Edit `index.html` to customize:
- School contact details in the Contact section
- Social media links in the footer
- Memory card content and dates
- Any other text or information

## Browser Compatibility

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Responsive Design

The website is fully responsive and works perfectly on:
- Desktop computers (1200px and above)
- Tablets (768px to 1199px)
- Mobile phones (below 768px)

## Customization Guide

### Colors
Primary colors used:
- Teal/Dark Green: `#1a5c6b`
- Light Teal: `#2d7a8f`
- Gold: `#ffd700`
- Light Gray: `#f5f5f5`

To change colors, edit the hex codes in `styles.css`.

### Fonts
The website uses 'Segoe UI' with system fonts as fallback. To change fonts, modify the `font-family` property in `styles.css`.

### Adding More Memory Cards
Copy the following structure and add it to the memories-grid:
```html
<div class="memory-card">
    <div class="memory-image" style="background: linear-gradient(135deg, #COLOR1 0%, #COLOR2 100%);"></div>
    <div class="memory-info">
        <h4>Event Title</h4>
        <p>Event description goes here.</p>
        <span class="memory-date">Month Year</span>
    </div>
</div>
```

### Adding Social Media Links
In the footer, update the social media links:
```html
<a href="YOUR_FACEBOOK_URL" title="Facebook"><i class="fab fa-facebook"></i></a>
<a href="YOUR_TWITTER_URL" title="Twitter"><i class="fab fa-twitter"></i></a>
<a href="YOUR_INSTAGRAM_URL" title="Instagram"><i class="fab fa-instagram"></i></a>
```

## Features Explained

### Smooth Scrolling
Click any navigation link to smoothly scroll to that section.

### Mobile Menu
On mobile devices, the navigation menu collapses into a hamburger menu that can be toggled.

### Form Validation
The contact form validates input before submission and shows a confirmation message.

### Animations
- Memory cards slide up when they come into view
- Hover effects on all interactive elements
- Smooth transitions on all interactive components

## Technologies Used

- **HTML5**: Semantic markup and structure
- **CSS3**: Modern styling with gradients, flexbox, and grid
- **JavaScript (ES6)**: Interactive features and animations
- **Font Awesome**: Icons for social media and feature icons

## Future Enhancements

Consider adding:
- Backend form submission (mail service)
- Image gallery with lightbox
- News/Blog section
- Student achievements section
- Online admissions portal
- Events calendar
- Staff directory

## Support

For any issues or suggestions, please contact: info@vishvodacollege.edu

---

**Motto: Together towards Victory**

© 2026 Vishvoda College. All rights reserved.
