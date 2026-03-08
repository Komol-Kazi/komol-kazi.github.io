# Web Developer Portfolio

A modern, responsive portfolio website built with HTML, CSS, and JavaScript.

## Features

✨ **Modern Design** - Clean and professional layout with smooth animations
📱 **Fully Responsive** - Works perfectly on all devices (mobile, tablet, desktop)
🖼️ **Profile Photo Section** - Easy integration of your profile picture
📄 **CV Download** - Downloadable CV/Resume option for visitors
📧 **Contact Form** - Functional feedback/communication section with validation
⚡ **Fast & Lightweight** - Pure HTML, CSS, and JavaScript (no frameworks required)
🎨 **Customizable** - Easy to modify colors, content, and sections

## Structure

```
portfolio-site/
│
├── index.html          # Main HTML file
├── css/
│   └── styles.css      # All styling
├── js/
│   └── script.js       # Interactive features
├── assets/             # Images and files
│   ├── profile.jpg     # Your profile photo (add yours)
│   ├── CV.pdf          # Your CV/Resume (add yours)
│   ├── project1.jpg    # Project screenshots (optional)
│   ├── project2.jpg
│   └── project3.jpg
└── README.md           # This file
```

## Getting Started

### 1. Add Your Files

**Profile Photo:**
- Add your profile photo as `assets/profile.jpg` (or .png)
- Recommended size: 500x500px square image

**CV/Resume:**
- Add your CV as `assets/CV.pdf`
- Any PDF file will work

**Project Images (optional):**
- Add project screenshots to the `assets` folder
- Update image names in `index.html` if needed

### 2. Customize Content

Open `index.html` and update:

**Personal Information:**
- Line 41-42: Your name and title
- Line 43: Your description
- Lines 50-60: Social media links
- Lines 184-196: Contact information

**About Section:**
- Lines 70-71: Your bio/description
- Lines 73-83: Your stats (years, projects, clients)

**Skills Section:**
- Lines 95-157: Your technical skills
- Adjust the skill bar widths (style="width: XX%")

**Projects:**
- Lines 167-256: Your project details
- Update titles, descriptions, technologies, and links

### 3. Customize Colors

Edit `css/styles.css` (lines 9-18) to change the color scheme:

```css
:root {
    --primary-color: #667eea;    /* Main brand color */
    --secondary-color: #764ba2;  /* Secondary brand color */
    --accent-color: #42e695;     /* Accent/highlight color */
    /* ... */
}
```

### 4. Open in Browser

Simply open `index.html` in any web browser to view your portfolio!

## Contact Form

The contact form includes:
- Client-side validation
- Email format checking
- Success/error messages
- Responsive design

**To make it functional:**

The form currently simulates submission. To connect it to a backend:

1. **Option 1: Email Service (Easy)**
   - Use services like FormSpree, Formsubmit, or EmailJS
   - No backend coding required

2. **Option 2: Custom Backend**
   - Uncomment the fetch code in `js/script.js` (lines 200-220)
   - Create a backend endpoint to handle form submissions
   - Common options: PHP, Node.js, Python Flask/Django

3. **Option 3: Static Forms**
   - Use Netlify Forms, Google Forms, or similar
   - Perfect for static hosting

## Customization Tips

### Adding New Sections

1. Add HTML structure in `index.html`
2. Add styling in `css/styles.css`
3. Add navigation link in the navbar
4. Update the smoothscroll behavior in `js/script.js`

### Changing Fonts

Replace the font in `css/styles.css` line 23:
```css
font-family: 'Your Font', sans-serif;
```

Add Google Fonts link in `index.html` head section.

### Adding Animations

The site uses CSS animations and Intersection Observer for scroll effects. Check `js/script.js` for animation logic.

## Browser Support

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Mobile browsers

## Deployment

You can deploy this portfolio to:

- **GitHub Pages** (Free)
- **Netlify** (Free)
- **Vercel** (Free)
- **Your own hosting** (Upload all files)

### GitHub Pages Deployment:

1. Create a GitHub repository
2. Upload all files
3. Go to Settings > Pages
4. Select main branch as source
5. Your site will be live at `username.github.io/repository-name`

## License

Free to use for personal and commercial projects.

## Support

For issues or questions, please reach out or modify as needed!

---

**Made with ❤️ using HTML, CSS, and JavaScript**
