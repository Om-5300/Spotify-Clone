# Spotify Clone

A responsive web application that replicates the core functionality and design of Spotify's web player interface. Built with React, HTML, CSS, and JavaScript, this project demonstrates modern web development practices and responsive design principles.

## 🎵 Features

- **Responsive Design**: Fully responsive layout that works on desktop, tablet, and mobile devices
- **Interactive UI**: Hamburger menu for mobile navigation with smooth animations
- **Dynamic Content**: Personalized greeting based on time of day
- **Music Categories**: Multiple sections including:
  - Recent Activity
  - Your Shows (Podcasts)
  - Made For You (Daily Mixes)
  - Charts (Top 50, Hot Hits)
  - Best Of Artists
  - Popular Shows
- **User Profile**: Dropdown profile menu with account options
- **Spotify-like Styling**: Authentic color scheme and typography matching Spotify's design

## 🛠️ Technologies Used

- **HTML5**: Semantic markup structure
- **CSS3**: 
  - Flexbox and Grid for layout
  - Custom properties (CSS variables)
  - Media queries for responsive design
  - Smooth transitions and animations
- **JavaScript**: 
  - React 17.0.2 for component-based architecture
  - React Hooks (useState) for state management
  - Event handling and DOM manipulation
- **External Libraries**:
  - Font Awesome for icons
  - Bootstrap 5.0.2 for additional styling utilities
  - Google Fonts (Poppins)

## 📁 Project Structure

```
Spotify-Clone/
├── index.html          # Main HTML file
├── style.css           # Stylesheet with responsive design
├── script.js           # React components and application logic
└── README.md           # Project documentation
```

## 🚀 Installation & Setup

1. **Clone the repository** (if applicable):
   ```bash
   git clone <repository-url>
   cd Spotify-Clone
   ```

2. **Open the project**:
   - Simply open `index.html` in your web browser
   - Or use a local development server:
     ```bash
     # Using Python 3
     python -m http.server 8000
     
     # Using Node.js (if you have http-server installed)
     npx http-server
     
     # Using PHP
     php -S localhost:8000
     ```

3. **Access the application**:
   - Navigate to `http://localhost:8000` in your browser
   - The application will load with all features functional

## 🎮 Usage

### Desktop Experience
- **Navigation**: Use the left sidebar for navigation between Home, Search, and Your Library
- **User Menu**: Click on your profile name in the top-right to access account options
- **Content Browsing**: Scroll through various music categories and playlists

### Mobile Experience
- **Hamburger Menu**: Tap the hamburger icon in the top-left to toggle the navigation menu
- **Responsive Layout**: Content automatically adjusts to screen size
- **Touch-Friendly**: All interactive elements are optimized for touch input

### Key Features
- **Dynamic Greeting**: The app displays "Good Morning/Afternoon/Evening" based on the current time
- **Interactive Elements**: Hover effects and smooth transitions throughout the interface
- **Content Categories**: Browse through different music and podcast categories

## 🎨 Design Features

- **Color Scheme**: Dark theme with Spotify's signature green (#1DB954) accents
- **Typography**: Poppins font family for modern, clean appearance
- **Layout**: Fixed sidebar with scrollable main content area
- **Animations**: Smooth transitions for menu toggles and hover effects
- **Responsive Breakpoints**: Optimized for various screen sizes

## 📱 Responsive Design

The application includes comprehensive responsive design with breakpoints for:
- **Desktop**: 1400px and above
- **Large Tablets**: 1000px - 1400px
- **Tablets**: 700px - 1000px
- **Mobile**: Below 700px
- **Small Mobile**: Below 400px

## 🔧 Customization

### Adding New Content
To add new music categories or playlists, modify the `Body` component in `script.js`:

```javascript
// Add new category section
React.createElement("div", { class: "category" },
  React.createElement("div", { class: "title" },
    React.createElement("h3", null, "Your New Category"),
    React.createElement("a", { href: "#" }, "SEE ALL")
  ),
  // Add category content here
)
```

### Styling Modifications
- Edit `style.css` to modify colors, layout, or animations
- Update media queries for different responsive breakpoints
- Modify CSS variables for consistent theming

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 🙏 Acknowledgments

- Inspired by Spotify's web player interface
- Icons provided by Font Awesome
- Styling utilities from Bootstrap
- Google Fonts for typography

## 📞 Support

If you have any questions or need help with the project, please open an issue in the repository or contact the maintainers.

---

**Note**: This is a demonstration project and is not affiliated with Spotify. All design elements are for educational purposes only.
