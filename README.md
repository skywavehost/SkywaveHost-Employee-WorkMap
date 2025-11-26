# SkywaveHost Landing Page

A modern, responsive landing page for SkywaveHost - a digital agency focused on AI automation, web design, and digital marketing.

## Features

- **Responsive Design**: Fully responsive layout that works on desktop, tablet, and mobile devices
- **Modern UI**: Clean, professional design with dark theme and orange accent colors
- **Animated Elements**:
  - Typing animation for the "AI" text
  - Blinking cursor effect
  - Floating geometric shapes
  - Smooth hover effects on buttons and navigation
- **Grid Background**: Subtle grid pattern for a modern tech aesthetic
- **Navigation**: Fixed header with smooth navigation links
- **Call-to-Action**: Prominent "Request a Quote" buttons

## File Structure

```
SkywaveHost-Employee-WorkMap/
├── index.html          # Main HTML file
├── styles.css          # Complete CSS styling
└── README.md          # This file
```

## How to Use

1. **Open the landing page**: Simply open `index.html` in any modern web browser
2. **Customize content**: Edit the text in `index.html` to match your needs
3. **Modify styling**: Adjust colors, fonts, and spacing in `styles.css`
4. **Add images**: Replace the image placeholder with actual team photos

## Customization Guide

### Changing Colors

Edit the CSS variables in `styles.css`:

```css
:root {
    --primary-bg: #0a1628;        /* Main background color */
    --accent-orange: #ff9a3c;     /* Orange accent color */
    --text-white: #ffffff;        /* White text */
    --text-gray: #a8b2c1;         /* Gray text */
}
```

### Adding Images

Replace the `.image-placeholder` section in the HTML with your own image:

```html
<div class="hero-image">
    <img src="your-image.jpg" alt="Team working">
</div>
```

### Modifying Navigation

Edit the navigation menu in `index.html`:

```html
<ul class="nav-menu">
    <li><a href="#your-link" class="nav-link">Your Link</a></li>
    <!-- Add more items as needed -->
</ul>
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Technologies Used

- HTML5
- CSS3 (Grid, Flexbox, Animations)
- Vanilla JavaScript (for typing animation)

## Future Enhancements

- Add smooth scroll behavior for navigation
- Integrate contact form
- Add portfolio section
- Implement lazy loading for images
- Add more interactive animations

## License

All rights reserved - SkywaveHost
