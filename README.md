# Portfolio Website - Ojas Sharma

A modern, animated portfolio website showcasing skills, projects, and professional information with smooth scroll animations and interactive elements.

## 🌟 Features

### Design & UI
- ✨ **Smooth Animations & Transitions** - Scroll-triggered animations with fade-in, scale-in, and rotate effects
- 📱 **Fully Responsive Design** - Optimized for desktop, tablet, and mobile devices
- 🎨 **Modern Gradient-Based UI** - Beautiful gradient color scheme with purple, pink, and blue accents
- 🌙 **Dark Theme** - Eye-friendly dark theme with vibrant accent colors
- 📊 **Scroll Progress Indicator** - Visual progress bar at the top showing scroll position

### Interactive Elements
- 🎯 **Smooth Navigation** - Fixed navbar with active section highlighting
- 🍔 **Mobile Hamburger Menu** - Animated mobile navigation menu
- 🎭 **Hover Effects** - Interactive hover animations on cards and buttons
- 📜 **Parallax Effects** - Subtle parallax scrolling on hero section
- 🔄 **Staggered Animations** - Sequential animation delays for visual appeal

### Sections
1. **Hero Section** - Introduction with animated profile image and social links
2. **About** - Personal information, education, and background
3. **Skills** - Technical skills showcase (Data Science, Python, Java, C++, SQL)
4. **Projects** - GitHub projects with links and descriptions
5. **Contact** - Email, GitHub, and LeetCode contact information

## 🚀 Quick Start

### Prerequisites
- A web browser (Chrome, Firefox, Safari, or Edge)
- A profile image (optional but recommended)

### Installation

1. **Clone or download this repository**
   ```bash
   git clone <repository-url>
   cd website
   ```

2. **Add Your Profile Image**
   - Place your profile image in the root directory
   - Name it exactly: `image.jpg`
   - Recommended size: 500x500px or larger (square aspect ratio)
   - Supported formats: JPG, PNG, WebP

3. **Open the Website**
   
   **Option A: Direct Open (Simple)**
   - Double-click `index.html` to open in your default browser
   
   **Option B: Local Server (Recommended)**
   ```bash
   # Using Python 3
   python -m http.server 8000
   
   # Using Node.js (http-server)
   npx http-server
   
   # Using PHP
   php -S localhost:8000
   ```
   Then open `http://localhost:8000` in your browser

## 📁 File Structure

```
website/
├── index.html          # Main HTML file
├── styles.css          # Styles, animations, and responsive design
├── script.js           # JavaScript functionality and scroll animations
├── image.jpg           # Profile image (add this file)
├── README.md           # This file
├── SETUP.md            # Quick setup guide
└── .gitignore          # Git ignore file
```

## 🛠️ Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Advanced animations, transitions, and responsive design
- **JavaScript (Vanilla)** - No frameworks, pure JavaScript for performance
- **Font Awesome 6.4.0** - Icons library
- **Google Fonts (Poppins)** - Typography

## 🎨 Customization

### Changing Colors
Edit the CSS variables in `styles.css` (lines 7-14):
```css
:root {
    --primary-color: #6366f1;    /* Main brand color */
    --secondary-color: #8b5cf6;  /* Secondary color */
    --accent-color: #ec4899;     /* Accent color */
    --dark-bg: #0f172a;          /* Background color */
    /* ... more variables ... */
}
```

### Updating Content
- **Personal Information**: Edit `index.html` sections
- **Skills**: Modify the skills grid in the Skills section
- **Projects**: Update project cards with your GitHub repositories
- **Contact**: Update email, GitHub, and LeetCode links

### Adjusting Animations
- **Animation Speed**: Modify transition durations in `styles.css`
- **Scroll Thresholds**: Adjust `threshold` and `rootMargin` in `script.js`
- **Parallax Speed**: Change `parallaxSpeed` value in `script.js`

## 📱 Responsive Breakpoints

- **Desktop**: 1200px and above
- **Tablet**: 768px - 1199px
- **Mobile**: Below 768px

## 🌐 Browser Support

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Opera (latest)

## ✨ Key Features Explained

### Scroll Animations
- **Section Titles**: Fade in with animated underline
- **Skill Cards**: Scale-in animation with staggered delays
- **Project Cards**: Fade-in from bottom
- **Contact Cards**: Rotate-in animation
- **About Text**: Sequential paragraph animations

### Performance Optimizations
- Intersection Observer API for efficient scroll detection
- RequestAnimationFrame for smooth animations
- CSS `will-change` property for GPU acceleration
- Throttled scroll events for better performance
- Passive event listeners

### Accessibility
- Semantic HTML structure
- ARIA labels on interactive elements
- Keyboard navigation support
- Screen reader friendly

## 📧 Contact Information

- **Email**: ojassharma176@gmail.com
- **GitHub**: [https://github.com/Ojas0120](https://github.com/Ojas0120)
- **LeetCode**: [https://leetcode.com/u/Ojas_Sharma_1122/](https://leetcode.com/u/Ojas_Sharma_1122/)

## 🎓 About

This portfolio website was created for **Ojas Sharma**, a second-year Computer Science Engineering student specializing in Data Science at SRM University.

## 📝 License

This project is open source and available under the MIT License.

## 🤝 Contributing

Feel free to fork this project and customize it for your own portfolio. If you find any bugs or have suggestions for improvements, please open an issue or submit a pull request.

## 🙏 Acknowledgments

- Font Awesome for icons
- Google Fonts for typography
- All the open-source communities that made this possible

---

**Note**: Remember to add your profile image as `image.jpg` in the root directory for the website to display correctly!

**Happy Coding! 🚀**
