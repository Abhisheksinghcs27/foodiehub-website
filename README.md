# FoodieHub - Food Ordering Landing Page

A complete, modern, and responsive food ordering website with full functionality built with HTML, CSS, and JavaScript.

## 🍕 Features

### Core Functionality
- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **Interactive Menu**: Browse food items by category with filtering
- **Shopping Cart**: Add items, adjust quantities, and checkout
- **User Authentication**: Login and signup modals
- **Search Functionality**: Search for specific food items
- **Order Tracking**: Simulated order tracking system

### User Experience
- **Modern UI/UX**: Clean, attractive design with smooth animations
- **Smooth Scrolling**: Navigation with smooth scroll effects
- **Real-time Updates**: Cart updates and notifications
- **Local Storage**: Cart persistence across browser sessions
- **Mobile-First**: Optimized for mobile devices

### Sections
1. **Hero Section**: Eye-catching landing area with call-to-action buttons
2. **Features**: Highlighting key benefits of the service
3. **Menu**: Interactive food menu with categories and search
4. **About**: Company information and story
5. **Contact**: Contact form and business information
6. **Footer**: Links, social media, and newsletter signup

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- No additional software required

### Installation
1. Clone or download the project files
2. Open `index.html` in your web browser
3. Start exploring the website!

### File Structure
```
food-ordering-website/
├── index.html          # Main HTML file
├── styles.css          # CSS styles and responsive design
├── script.js           # JavaScript functionality
└── README.md           # Project documentation
```

## 🛠️ Technologies Used

- **HTML5**: Semantic markup and structure
- **CSS3**: Modern styling with Flexbox and Grid
- **JavaScript (ES6+)**: Interactive functionality
- **Font Awesome**: Icons
- **Google Fonts**: Typography (Poppins)
- **Unsplash**: High-quality food images

## 📱 Features in Detail

### Menu System
- **12 Food Items**: Including pizzas, burgers, pasta, salads, and desserts
- **Category Filtering**: Filter by food type (All, Pizza, Burgers, Pasta, Salads, Desserts)
- **Search Function**: Real-time search through menu items
- **Add to Cart**: One-click add items to shopping cart

### Shopping Cart
- **Sidebar Design**: Sliding cart panel
- **Quantity Controls**: Increase/decrease item quantities
- **Remove Items**: Remove items from cart
- **Total Calculation**: Real-time price updates
- **Checkout Process**: Simulated order placement
- **Cart Persistence**: Items saved in local storage

### User Interface
- **Fixed Navigation**: Sticky header with smooth scroll
- **Modal Windows**: Login and signup forms
- **Notifications**: Success, error, and info messages
- **Responsive Grid**: Adaptive layout for all screen sizes
- **Hover Effects**: Interactive elements with smooth transitions

### Animations
- **Scroll Animations**: Elements animate as they come into view
- **Button Interactions**: Click animations and hover effects
- **Cart Transitions**: Smooth sliding cart panel
- **Loading States**: Visual feedback for user actions

## 🎨 Design Features

### Color Scheme
- **Primary**: #ff6b6b (Coral Red)
- **Secondary**: #667eea (Blue)
- **Background**: #f8f9fa (Light Gray)
- **Text**: #333 (Dark Gray)

### Typography
- **Font Family**: Poppins (Google Fonts)
- **Weights**: 300, 400, 500, 600, 700
- **Responsive**: Scales appropriately on all devices

### Layout
- **Grid System**: CSS Grid for modern layouts
- **Flexbox**: Flexible component layouts
- **Container**: Max-width 1200px with responsive padding
- **Spacing**: Consistent spacing using rem units

## 📋 Menu Items

### Pizza Category
- Margherita Pizza ($14.99)
- Pepperoni Pizza ($16.99)
- BBQ Chicken Pizza ($17.99)

### Burger Category
- Classic Burger ($12.99)
- Cheese Burger ($13.99)
- Bacon Cheeseburger ($15.99)

### Pasta Category
- Spaghetti Carbonara ($15.99)
- Fettuccine Alfredo ($14.99)

### Salad Category
- Caesar Salad ($9.99)
- Greek Salad ($10.99)

### Dessert Category
- Chocolate Cake ($7.99)
- Tiramisu ($8.99)

## 🔧 Customization

### Adding New Menu Items
To add new menu items, edit the `menuItems` array in `script.js`:

```javascript
{
    id: 13,
    name: "New Item Name",
    description: "Item description",
    price: 12.99,
    category: "category-name",
    image: "image-url"
}
```

### Changing Colors
Modify the CSS custom properties in `styles.css`:

```css
:root {
    --primary-color: #ff6b6b;
    --secondary-color: #667eea;
    --background-color: #f8f9fa;
    --text-color: #333;
}
```

### Adding New Categories
1. Add category button to HTML
2. Update filter function in JavaScript
3. Add menu items with new category

## 📱 Mobile Responsiveness

The website is fully responsive with breakpoints at:
- **Desktop**: 1200px and above
- **Tablet**: 768px to 1199px
- **Mobile**: Below 768px

### Mobile Features
- **Hamburger Menu**: Collapsible navigation
- **Touch-Friendly**: Large touch targets
- **Optimized Images**: Responsive image sizing
- **Simplified Layout**: Stacked elements on small screens

## 🚀 Performance Features

- **Optimized Images**: High-quality images from Unsplash
- **Minimal Dependencies**: Only essential external resources
- **Efficient JavaScript**: Modern ES6+ code
- **CSS Optimization**: Efficient selectors and properties
- **Local Storage**: Reduces server requests

## 🔒 Security Features

- **Form Validation**: Client-side input validation
- **XSS Prevention**: Safe HTML rendering
- **Secure Practices**: No sensitive data storage

## 🌟 Future Enhancements

Potential improvements for the future:
- **Backend Integration**: Real order processing
- **Payment Gateway**: Stripe/PayPal integration
- **User Profiles**: Account management
- **Order History**: Past order tracking
- **Reviews & Ratings**: Customer feedback system
- **Delivery Tracking**: Real-time GPS tracking
- **Multi-language**: Internationalization
- **Dark Mode**: Theme switching
- **PWA Features**: Offline functionality

## 📞 Support

For questions or support:
- **Email**: info@foodiehub.com
- **Phone**: +1 (555) 123-4567
- **Address**: 123 Food Street, Cuisine City, CC 12345

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- **Unsplash**: For high-quality food images
- **Font Awesome**: For beautiful icons
- **Google Fonts**: For typography
- **Modern CSS**: For layout techniques

---

**Built with ❤️ for food lovers everywhere!**
