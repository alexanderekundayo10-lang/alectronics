# Alectronics - E-commerce Website

A modern, responsive e-commerce website for selling spare parts and electronic devices.

## Features

- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Product Catalog**: Browse and filter products by category
- **Product Filtering**: Filter products by Processors, Memory, Power Supplies, and Cables
- **Shopping Cart**: Add products to cart with instant feedback
- **Newsletter Subscription**: Subscribe to get exclusive deals
- **Contact Form**: Get in touch with the support team
- **Smooth Animations**: Interactive animations and transitions
- **Modern Color Scheme**: Signature colors - Green Z (#1a5f3f), Lime Green (#00ff00), Blue (#0066cc), Black (#000000), and White (#ffffff)

## Color Palette

- **Primary Green**: `#1a5f3f` - Main brand color
- **Lime Green**: `#00ff00` - Accent and highlights
- **Bright Green**: `#32cd32` - Secondary accent
- **Primary Blue**: `#0066cc` - Complementary color
- **Dark Blue**: `#003d99` - Darker shade for depth
- **Black**: `#000000` - Text and backgrounds
- **White**: `#ffffff` - Backgrounds and text contrast

## Project Structure

```
alectronics/
├── index.html          # Main HTML file
├── css/
│   └── styles.css      # Styling and responsive design
├── js/
│   └── script.js       # JavaScript functionality
└── images/             # Image directory (for future use)
```

## Files Description

### index.html
- Complete HTML structure with semantic markup
- Navigation bar with mobile menu
- Hero section with call-to-action
- Features section highlighting company benefits
- Product catalog with filtering
- About section with company information
- Newsletter signup
- Contact information and form
- Footer with links and social media

### css/styles.css
- Complete responsive design
- Color variables using CSS custom properties
- Mobile-first approach
- Smooth transitions and animations
- Flexbox and Grid layouts
- Hover effects and interactive states

### js/script.js
- Mobile menu toggle functionality
- Scroll-to-top button
- Product filtering system
- Shopping cart functionality
- Newsletter form handling
- Contact form submission
- Smooth scrolling
- Intersection Observer for scroll animations
- Notification system

## Features Implemented

### Navigation
- Sticky navigation bar
- Mobile hamburger menu
- Smooth scrolling to sections
- Cart icon with counter

### Products
- 6 featured products with icons
- Category filtering (All, Processors, Memory, Power Supplies, Cables)
- Product cards with images, descriptions, prices, and ratings
- Add to cart functionality with feedback

### User Interactions
- Toast notifications for actions (cart, newsletter, contact)
- Animated button feedback
- Scroll-to-top button appears after scrolling
- Smooth animations on page elements
- Form validation and feedback

### Responsive Design
- Mobile-first approach
- Breakpoints for tablets (768px) and phones (480px)
- Flexible grid layouts
- Touch-friendly buttons and spacing

## How to Use

1. **Open the Website**: Open `index.html` in a web browser
2. **Browse Products**: Navigate to the Products section to see available items
3. **Filter Products**: Use the filter buttons to view specific categories
4. **Add to Cart**: Click "Add to Cart" to add items (functionality ready for backend integration)
5. **Subscribe**: Enter your email in the newsletter section
6. **Contact**: Fill out the contact form to send messages

## Browser Compatibility

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## Future Enhancements

- Backend integration for shopping cart
- Payment gateway integration
- User authentication
- Order tracking
- Product search functionality
- Customer reviews and ratings
- Wishlist feature
- Live chat support
- Multiple language support

## Customization

### Change Colors
Edit the CSS variables in `css/styles.css`:
```css
:root {
    --primary-green: #1a5f3f;
    --lime-green: #00ff00;
    --primary-blue: #0066cc;
    /* ... other colors ... */
}
```

### Add Products
Edit the product cards in `index.html` under the "Products Section" or modify the data in JavaScript.

### Update Content
- Update text content directly in `index.html`
- Modify company information in the About section
- Update contact details in the Contact section

## Credits

- Font Awesome for icons
- Modern responsive design practices
- CSS custom properties for easy customization

## License

This project is open source and available for personal and commercial use.

---

**Alectronics** - Your trusted source for quality electronics and spare parts!
