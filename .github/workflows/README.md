# SportStore - Sports Clothing Website

A modern, responsive sports clothing e-commerce website inspired by Decathlon.in, built with HTML, CSS, and JavaScript.

## Features

### 🏪 E-commerce Functionality
- **Product Catalog**: Browse products by category with filtering and sorting
- **Shopping Cart**: Add/remove items, update quantities, view total
- **Product Details**: Detailed product pages with image galleries, reviews, and specifications
- **Search**: Search products by name
- **Wishlist**: Add products to wishlist (UI implemented)

### 🎨 Modern Design
- **Responsive Layout**: Works perfectly on desktop, tablet, and mobile
- **Hero Slider**: Auto-rotating promotional banners
- **Interactive Elements**: Hover effects, smooth transitions, micro-interactions
- **Professional UI**: Clean, modern design inspired by leading sports retailers

### 📱 User Experience
- **Intuitive Navigation**: Easy-to-use menu with dropdown categories
- **Product Filtering**: Filter by category (clothing, footwear, equipment)
- **Sorting Options**: Sort by price (low to high, high to low) and name
- **Load More**: Progressive product loading
- **Notifications**: User-friendly toast notifications

### 🛍️ Product Features
- **Product Cards**: Display price, ratings, reviews, and badges
- **Image Gallery**: Thumbnail navigation with zoom capability
- **Size & Color Selection**: Interactive size and color pickers
- **Quantity Controls**: Easy quantity adjustment
- **Customer Reviews**: Rating system and review submission
- **Related Products**: Cross-selling product recommendations

## Pages

### 1. Homepage (`index.html`)
- Hero section with promotional banners
- Category shopping grid
- Featured products with filtering
- Hot deals section
- Newsletter subscription
- Complete footer with links

### 2. Product Detail Page (`product.html`)
- Product image gallery with thumbnails
- Detailed product information
- Size and color selection
- Quantity selector
- Customer reviews and ratings
- Related products
- Shipping and return information

## Technical Implementation

### HTML Structure
- Semantic HTML5 elements
- Accessible markup with proper ARIA labels
- SEO-friendly meta tags
- Structured content hierarchy

### CSS Features
- **CSS Grid & Flexbox**: Modern layout techniques
- **CSS Variables**: Consistent theming
- **Responsive Design**: Mobile-first approach
- **Animations**: Smooth transitions and hover effects
- **Component-based**: Modular CSS architecture

### JavaScript Functionality
- **ES6+ Features**: Modern JavaScript syntax
- **DOM Manipulation**: Dynamic content updates
- **Event Handling**: Interactive user interface
- **Local Storage**: Cart persistence (can be extended)
- **Image Lazy Loading**: Performance optimization
- **Form Validation**: Client-side validation

## File Structure

```
store/
├── index.html              # Homepage
├── product.html            # Product detail page
├── css/
│   ├── style.css           # Main styles
│   └── product.css         # Product page styles
├── js/
│   ├── script.js           # Main JavaScript functionality
│   └── product.js          # Product page JavaScript
└── README.md               # Documentation
```

## Getting Started

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- Local web server (optional, for development)

### Installation
1. Clone or download the project files
2. Place them in your web server directory (e.g., `c:\xampp\htdocs\store`)
3. Access the website via `http://localhost/store` or open `index.html` directly

### Development
- Use a local web server for best results
- Open browser developer tools to debug
- Test responsive design using device simulation

## Browser Support

- ✅ Chrome 60+
- ✅ Firefox 55+
- ✅ Safari 12+
- ✅ Edge 79+
- ✅ Mobile browsers

## Features Breakdown

### Shopping Cart
- Add products with size and color variants
- Update quantities with +/- controls
- Remove items from cart
- Calculate total price
- Cart item counter in navigation
- Slide-out cart sidebar

### Product Display
- Grid layout with responsive columns
- Product images with hover effects
- Price display with discount badges
- Star ratings and review counts
- Quick action buttons (wishlist, quick view)
- Load more functionality

### Search & Filter
- Real-time product search
- Category filtering (All, Clothing, Footwear, Equipment)
- Price sorting (low to high, high to low)
- Name sorting (alphabetical)
- Filter and sort combinations

### User Interface
- Sticky navigation header
- Mobile-responsive hamburger menu
- Smooth scrolling navigation
- Toast notifications for user actions
- Loading states and transitions
- Hover and focus states

## Customization

### Adding New Products
Update the `products` array in `js/script.js`:

```javascript
{
    id: 1,
    name: "Product Name",
    category: "clothing",
    price: 999,
    originalPrice: 1499,
    image: "image-url.jpg",
    rating: 4.5,
    reviews: 128,
    badge: "Best Seller"
}
```

### Changing Colors
Update CSS variables in `css/style.css`:

```css
:root {
    --primary-color: #e74c3c;
    --secondary-color: #3498db;
    --text-color: #333;
    --background-color: #f8f9fa;
}
```

### Adding Categories
1. Update category data in JavaScript
2. Add new filter buttons in HTML
3. Update CSS for new category styles

## Performance Considerations

- **Image Optimization**: Uses compressed images from Unsplash
- **Lazy Loading**: Images load as they come into viewport
- **CSS Optimization**: Efficient selectors and minimal reflows
- **JavaScript Efficiency**: Event delegation and DOM batching
- **Responsive Images**: Appropriate image sizes for different devices

## Future Enhancements

### Backend Integration
- Product database connectivity
- User authentication system
- Payment gateway integration
- Order management system

### Advanced Features
- Product comparison tool
- Advanced search with filters
- User accounts and order history
- Product recommendations engine
- Multi-language support

### Performance
- Service worker for offline functionality
- Image CDN integration
- Code splitting and lazy loading
- Server-side rendering

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is for educational purposes. Feel free to use and modify for your own projects.

## Support

For questions or support, please open an issue in the project repository.

---

**Built with ❤️ using HTML, CSS, and JavaScript**
