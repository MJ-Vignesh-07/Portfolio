# Personal Portfolio Website - Vignesh M J

A simple, beginner-friendly personal portfolio website showcasing education, skills, projects, certifications, and contact information.

## 📁 Project Structure

```
Portfolio/
├── index.html      # Main HTML file with all sections
├── style.css       # CSS styling with responsive design
├── script.js       # JavaScript for interactivity
└── README.md       # This file
```

## 🚀 How to Run the Website Locally

### Method 1: Direct Opening (Simplest)
1. Navigate to the `Portfolio` folder on your Desktop
2. Double-click on `index.html`
3. The website will open in your default web browser

### Method 2: Using VS Code Live Server (Recommended for Development)
1. Open VS Code
2. Install the "Live Server" extension (if not already installed)
   - Click on Extensions icon in the sidebar
   - Search for "Live Server"
   - Click Install
3. Open the Portfolio folder in VS Code
4. Right-click on `index.html`
5. Select "Open with Live Server"
6. The website will open in your browser with auto-reload on changes

### Method 3: Using Python HTTP Server
1. Open Command Prompt or PowerShell
2. Navigate to the Portfolio folder:
   ```
   cd C:\Users\M.J.Vignesh\OneDrive\Desktop\Portfolio
   ```
3. Run a simple HTTP server:
   - For Python 3:
     ```
     python -m http.server 8000
     ```
   - For Python 2:
     ```
     python -m SimpleHTTPServer 8000
     ```
4. Open your browser and go to: `http://localhost:8000`

## 📱 Features

- **Responsive Design**: Works perfectly on mobile, tablet, and desktop
- **Smooth Navigation**: Click navigation links for smooth scrolling to sections
- **Mobile Menu**: Hamburger menu for easy navigation on mobile devices
- **Professional Styling**: Clean and minimal design suitable for a student portfolio
- **Animated Elements**: Subtle fade-in animations for better user experience
- **Active Link Highlighting**: Navigation highlights the current section

## 📄 Sections Included

1. **Home** - Introduction with name, role, and career objective
2. **About Me** - Detailed profile, languages, and soft skills
3. **Education** - Academic history with grades
4. **Skills** - Technical skills organized by category
5. **Projects** - MealChain project details
6. **Certifications** - Hackathon certification and sports achievements
7. **Contact** - Email, phone, address, and social media links

## 🎨 Customization Guide

### Changing Colors
Open `style.css` and modify the CSS variables at the top:
```css
:root {
    --primary-color: #2563eb;      /* Change this for main color */
    --secondary-color: #1e40af;    /* Change this for secondary color */
    /* ... other colors ... */
}
```

### Adding More Projects
1. Open `index.html`
2. Find the `<!-- Projects Section -->` comment
3. Copy the `<div class="project-card">` block
4. Paste it below the existing project
5. Update the content with your new project details

### Adding More Skills
1. Open `index.html`
2. Find the `<!-- Skills Section -->` comment
3. Add new skills in the appropriate category:
   ```html
   <div class="skill-item">Your New Skill</div>
   ```

### Updating Contact Information
1. Open `index.html`
2. Find the `<!-- Contact Section -->` comment
3. Update email, phone, address, or social links as needed

## 🔧 Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Styling with Flexbox and Grid
- **JavaScript** - Interactivity and animations
- **No frameworks** - Pure vanilla code for learning

## 📝 Code Comments

All code files are well-commented to help you understand:
- **HTML**: Comments explain each section and important elements
- **CSS**: Comments describe styling rules and responsive breakpoints
- **JavaScript**: Comments explain each function and event listener

## 🌐 Browser Compatibility

This website works on:
- ✅ Google Chrome (recommended)
- ✅ Mozilla Firefox
- ✅ Microsoft Edge
- ✅ Safari
- ✅ Opera

## 📱 Responsive Breakpoints

- **Mobile**: Up to 768px width
- **Tablet**: 769px to 1024px width
- **Desktop**: Above 1024px width

## 🎓 Learning Resources

If you want to learn more about the technologies used:
- [HTML Tutorial - MDN](https://developer.mozilla.org/en-US/docs/Web/HTML)
- [CSS Tutorial - MDN](https://developer.mozilla.org/en-US/docs/Web/CSS)
- [JavaScript Tutorial - MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

## 📞 Support

If you encounter any issues or have questions:
- Review the code comments in each file
- Check browser console for errors (Press F12)
- Ensure all three files (HTML, CSS, JS) are in the same folder

## ✨ Future Enhancements (Optional)

Consider adding these features as you learn more:
- Contact form with email functionality
- Dark mode toggle
- More project showcases
- Blog section
- Downloadable resume PDF
- Visitor counter
- Testimonials section

---

**Developed by Vignesh M J**  
Last Updated: December 2025
