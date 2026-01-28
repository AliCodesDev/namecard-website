# Personal Name Card Website

A beautiful personal portfolio website built with Flask. Showcase your profile, skills, and information with a modern responsive design.

## Features

- **Responsive Design**: Works on desktop, tablet, and mobile
- **Modern UI**: Professional name card template
- **HTML Templates**: Dynamic page rendering
- **Static Assets**: CSS, JavaScript, and images
- **Single Page Focus**: Name card styled single page
- **Easy Customization**: Update content in templates

## How to Use

1. **Install Flask**: `pip install flask`

2. **Run server**: `python server.py`

3. **Open browser**: Navigate to `http://localhost:5000`

## File Structure

```
day55_NameCard/
├── server.py            # Flask application
├── static/
│   ├── css/
│   │   ├── fontawesome-all.min.css
│   │   └── main.css
│   ├── images/
│   │   └── [your images]
│   ├── js/
│   │   ├── breakpoints.min.js
│   │   ├── browser.min.js
│   │   ├── jquery.min.js
│   │   ├── jquery.scrollex.min.js
│   │   ├── jquery.scrolly.min.js
│   │   ├── main.js
│   │   └── util.js
│   ├── sass/
│   │   ├── main.scss
│   │   └── libs/
│   └── webfonts/
└── templates/
    └── index.html       # Main template
```

## Requirements

- Python 3.x
- Flask

## Installation

```bash
pip install flask
```

## Basic Flask Setup

```python
from flask import Flask, render_template

app = Flask(__name__)

@app.route('/')
def home():
    return render_template("index.html")

if __name__ == '__main__':
    app.run(debug=True)
```

## Customization

### Update Personal Info

Edit `templates/index.html`:

- Name
- Headline/Title
- Bio/Description
- Contact information
- Social media links
- Skills
- Experience

### Styling

Modify `static/css/main.css`:

- Colors
- Fonts
- Layout
- Spacing
- Responsive breakpoints

### JavaScript

Customize `static/js/main.js`:

- Scroll effects
- Animations
- Interactions
- Event handlers

## Template Structure

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Your Name</title>
    <link rel="stylesheet" href="{{ url_for('static', filename='css/main.css') }}">
</head>
<body>
    <div id="wrapper">
        <!-- Name Card -->
        <div id="bg"></div>
        <div id="overlay"></div>
        
        <!-- Your content -->
        
    </div>
    
    <script src="{{ url_for('static', filename='js/main.js') }}"></script>
</body>
</html>
```

## Static Files

### CSS

- Include Font Awesome for icons
- Bootstrap or custom grid system
- Responsive design
- Animation keyframes

### JavaScript

- jQuery for DOM manipulation
- Scroll effects
- Smooth animations
- Event listeners

### Images

- Profile picture
- Background images
- Social icons
- Project screenshots

### Webfonts

- Custom fonts loaded locally
- Fallback font stack
- Font weights and styles

## Features to Add

### Contact Form

```python
@app.route('/contact', methods=['GET', 'POST'])
def contact():
    if request.method == 'POST':
        # Handle form submission
        email = request.form['email']
        message = request.form['message']
        # Send email or save to database
        return "Message sent!"
    return render_template('contact.html')
```

### Projects Showcase

```python
projects = [
    {'title': 'Project 1', 'description': '...', 'image': '...'},
    {'title': 'Project 2', 'description': '...', 'image': '...'},
]

@app.route('/')
def home():
    return render_template("index.html", projects=projects)
```

### Skills Display

```python
skills = {
    'Frontend': ['HTML', 'CSS', 'JavaScript'],
    'Backend': ['Python', 'Flask', 'SQL'],
    'Tools': ['Git', 'VS Code', 'Docker'],
}

@app.route('/')
def home():
    return render_template("index.html", skills=skills)
```

## Content Sections

### Header/Hero

- Profile image
- Name
- Title/Headline
- Brief bio

### About

- Extended bio
- Background
- Interests
- Values

### Skills

- Technical skills
- Expertise areas
- Proficiencies
- Tools and technologies

### Experience

- Work history
- Projects
- Achievements
- Timeline

### Contact

- Email address
- Social links
- Contact form
- Location

### Footer

- Copyright
- Links
- Social icons
- Additional info

## SEO Optimization

```html
<head>
    <meta name="description" content="Your professional name card">
    <meta name="keywords" content="developer, portfolio, name">
    <meta name="author" content="Your Name">
    <link rel="canonical" href="https://yoursite.com">
</head>
```

## Deployment

### Heroku

```bash
heroku create your-app-name
git push heroku main
```

### PythonAnywhere

- Upload files
- Configure Flask app
- Set up domain

### GitHub Pages + Flask

- Deploy to services like Vercel, Netlify
- Or use static host with Flask API backend

## Performance Tips

1. **Minimize CSS/JS**: Minify files for production
2. **Compress Images**: Reduce file sizes
3. **Lazy Load Images**: Load on scroll
4. **Cache Headers**: Set browser caching
5. **CDN**: Use Content Delivery Network

## Browser Compatibility

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## Accessibility

```html
<!-- Use semantic HTML -->
<nav>Navigation</nav>
<main>Content</main>
<footer>Footer</footer>

<!-- ARIA labels -->
<button aria-label="Toggle menu">☰</button>

<!-- Alt text for images -->
<img src="profile.jpg" alt="Profile picture">
```

## Mobile Responsive

```css
/* Mobile first approach */
@media (min-width: 768px) {
    /* Tablet and up */
}

@media (min-width: 1024px) {
    /* Desktop */
}
```

## Running Locally

```bash
# Install dependencies
pip install flask

# Run server
python server.py

# Visit
# http://localhost:5000
```

## Production Deployment

```python
if __name__ == '__main__':
    app.run(debug=False, host='0.0.0.0')
```

## Resources

- Flask: <https://flask.palletsprojects.com/>
- Font Awesome: <https://fontawesome.com/>
- Responsive Design: <https://www.responsive.org/>
- Accessibility: <https://www.w3.org/WAI/>

## Tips for Great Name Cards

1. **Keep it clean**: Don't overcomplicate
2. **Show personality**: Let your style shine
3. **Mobile first**: Most visitors use mobile
4. **Fast loading**: Optimize assets
5. **Clear CTA**: Easy to contact you
6. **Update regularly**: Keep content fresh
7. **Unique design**: Stand out from others

Showcase yourself beautifully! 🌟
