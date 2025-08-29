# Portfolio Resume Website

## Overview
This is a modern, responsive portfolio resume website template designed to showcase your professional skills, experience, and projects. It features a clean design with smooth animations and interactive elements.

## Features
- Responsive design that works on all devices (desktop, tablet, mobile)
- Interactive navigation with smooth scrolling
- Animated typing effect in the hero section
- Skills visualization with progress bars
- Timeline-based experience section
- Filterable projects/portfolio section
- Contact form
- Social media integration
- Modern animations and transitions

## How to Use

### Basic Setup
1. Clone or download this repository
2. Open `index.html` in your preferred text editor
3. Customize the content with your personal information

### Customization

#### Personal Information
Update the following sections in `index.html` with your information:

- **Header**: Update the navigation links if needed
- **Hero Section**: Change your name, profession, and introduction
- **About Section**: Update your bio, personal details, and resume link
- **Skills Section**: Modify skills and proficiency levels
- **Experience Section**: Update your work history
- **Projects Section**: Add your own projects with descriptions and links
- **Contact Section**: Update your contact information
- **Footer**: Update copyright information and social links

#### Styling
The website uses CSS variables for easy customization. Open `styles.css` and modify the root variables at the top of the file to change the color scheme:

```css
:root {
    --primary-color: #4a6cf7; /* Main accent color */
    --secondary-color: #6c757d; /* Secondary text color */
    --dark-color: #212529; /* Dark text color */
    --light-color: #f8f9fa; /* Light background color */
    /* ... other variables ... */
}
```

#### Adding Projects
To add a new project to the portfolio section, copy and paste the following structure inside the `.projects-grid` div and update the content:

```html
<div class="project-card" data-category="your-category">
    <div class="project-img">
        <img src="path/to/your/image.jpg" alt="Project Name">
    </div>
    <div class="project-info">
        <h3>Project Name</h3>
        <p>Project description goes here.</p>
        <div class="project-tags">
            <span>Tag 1</span>
            <span>Tag 2</span>
            <span>Tag 3</span>
        </div>
        <div class="project-links">
            <a href="#" target="_blank"><i class="fas fa-external-link-alt"></i> Live Demo</a>
            <a href="#" target="_blank"><i class="fab fa-github"></i> Source Code</a>
        </div>
    </div>
</div>
```

#### JavaScript Customization
You can modify the `script.js` file to change the typing effect text, animation speeds, or add new interactive features.

### Deployment

#### Using Your Domain
To deploy this website with your domain:

1. Upload all files to your web hosting server
2. Point your domain to the directory containing these files
3. Ensure your hosting provider supports HTML, CSS, and JavaScript files

#### Using GitHub Pages
You can also deploy this website using GitHub Pages:

1. Push this repository to your GitHub account
2. Go to repository settings
3. Navigate to the "Pages" section
4. Select the branch you want to deploy (usually `main` or `master`)
5. Your site will be published at `https://yourusername.github.io/repository-name/`

## Browser Compatibility
This website is compatible with all modern browsers including:
- Chrome
- Firefox
- Safari
- Edge

## Credits
- Font Awesome for icons
- Google Fonts for typography
- Placeholder images from [placehold.co](https://placehold.co)

## License
Feel free to use this template for your personal portfolio. Attribution is appreciated but not required.

---

Feel free to reach out if you have any questions or need assistance customizing your portfolio website!
