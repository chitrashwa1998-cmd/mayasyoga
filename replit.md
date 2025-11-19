# Maya's Yoga Studio - Portfolio Landing Page

## Overview

This is a fully responsive, modern landing page for a yoga instructor portfolio. Built with pure HTML5, CSS3, and vanilla JavaScript, the site showcases yoga classes, instructor credentials, gallery images, testimonials, and contact information. The design features a calming color palette with earth tones, smooth animations, and interactive elements to create an engaging user experience.

## Recent Changes

**November 19, 2024:**
- Initial project creation with complete landing page implementation
- Implemented all required sections: Hero, About, Services, Gallery, Testimonials, FAQ, and Contact
- Added responsive design with mobile-first approach and breakpoints at 968px and 640px
- Created interactive FAQ accordion with JavaScript toggle functionality
- Configured Python HTTP server workflow to serve static content on port 5000
- **Added fixed navigation bar** with branding name "Maya's Yoga Studio" and navigation tabs (Home, About, Classes, Gallery, Testimonials, FAQ, Contact)
- Implemented smooth scrolling for all navigation links
- Added responsive hamburger menu for mobile devices with slide-in panel
- Navigation features hover effects with underline animation and color transitions

## User Preferences

- Preferred communication style: Simple, everyday language
- Frontend-only implementation with no backend or database requirements
- Modern, clean design aesthetic with hover effects and smooth transitions

## Project Architecture

### Technology Stack

**Core Technologies:**
- Pure HTML5 (no frameworks)
- Vanilla CSS3 with CSS custom properties for theming
- Vanilla JavaScript (no libraries or frameworks)

**External Resources:**
- Font Awesome 6.4.0 (icons via CDN)
- Google Fonts: Playfair Display (headings) and Poppins (body text)
- Unsplash images for hero background, instructor photo, and gallery

### File Structure

```
/
├── index.html          # Main HTML structure with all sections
├── styles.css          # Complete CSS styling with responsive design
├── script.js           # JavaScript for FAQ toggle and smooth scrolling
├── .gitignore          # Git ignore configuration
└── replit.md           # Project documentation
```

### Design System

**Color Palette:**
- Primary: `#7C9885` (sage green)
- Secondary: `#C8B8A8` (warm beige)
- Accent: `#E8DCC4` (soft cream)
- Dark: `#3A4A3D` (deep forest green)
- Light: `#F5F1E8` (warm white)

**Typography:**
- Headings: Playfair Display (serif, weights 400/600/700)
- Body: Poppins (sans-serif, weights 300/400/500/600)

### Key Features

1. **Hero Section**
   - Full-screen height with background image and overlay
   - Inspiring tagline with fade-in animations
   - Call-to-action button with hover effects and smooth scroll navigation

2. **About Section**
   - Two-column layout (image + content) on desktop
   - Instructor biography with certifications display
   - Teaching philosophy and credentials with Font Awesome icons

3. **Services/Classes Section**
   - Responsive grid of service cards (6 offerings)
   - Icon-based visual hierarchy with gradient circles
   - Hover effects: elevation, shadow, and scale transformations
   - Duration badges for each class type

4. **Gallery Section**
   - Responsive masonry-style grid layout
   - Image hover effects with zoom and overlay
   - Search icon overlay on hover for visual feedback

5. **Testimonials Section**
   - Quote-style cards with student feedback
   - Avatar images with author information
   - Hover elevation effects for interactivity

6. **FAQ Section**
   - JavaScript-powered accordion functionality
   - Single-panel open behavior (closes others when one opens)
   - Smooth transitions for expand/collapse animations
   - Rotating chevron icons to indicate state

7. **Contact Section**
   - Contact information cards (phone, email, location)
   - Social media links with icon buttons
   - Hover effects on all interactive elements

### Responsive Design

**Breakpoints:**
- Desktop: Default (1200px max-width container)
- Tablet: 968px and below
- Mobile: 640px and below

**Responsive Features:**
- Fluid grid layouts that adapt to viewport size
- Mobile-first approach with `min-width` media queries
- Background attachment changes on mobile for better performance
- Single-column layouts on small screens
- Adjusted typography scaling for readability

### JavaScript Functionality

**FAQ Toggle:**
- Event-driven accordion behavior
- Closes all panels before opening selected one
- Smooth height transitions via CSS
- Icon rotation animation on toggle

**Smooth Scrolling:**
- Hero CTA button scrolls to Services section
- Uses `scrollIntoView()` API with smooth behavior
- Prevents default anchor behavior

### Performance Optimizations

- Google Fonts loaded with `preconnect` for faster loading
- External images served from CDN with size parameters
- CSS animations use GPU-accelerated properties (transform, opacity)
- No JavaScript frameworks or heavy libraries
- Minimal dependencies for fast load times

## Browser Compatibility

- Modern browsers (Chrome, Firefox, Safari, Edge)
- ES6+ JavaScript features
- CSS Custom Properties (no IE11 support)
- Flexbox and CSS Grid layouts

## Deployment

The site is served using Python's built-in HTTP server on port 5000 and configured for Replit's webview. No build process or compilation required—just pure static files ready to serve.

## Future Enhancements

Potential improvements for future iterations:
- Add favicon for browser tab branding
- Implement image lightbox/modal for gallery viewing
- Add Open Graph and social media preview metadata
- Create smooth scroll navigation with fixed header menu
- Implement CSS scroll-triggered animations for sections
- Add image carousel/slider for testimonials or gallery
- Enhance accessibility with ARIA labels and keyboard navigation
