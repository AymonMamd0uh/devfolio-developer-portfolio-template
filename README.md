# DevFolio — Developer Portfolio Template

A polished, responsive one-page developer portfolio built with **HTML5, CSS3 and Vanilla JavaScript**.

The project is intentionally dependency-free on the frontend: there is no React, Vue, Bootstrap, Tailwind or build step required. Download the folder, edit the content, and open `index.html`.

---

## ✨ Features

- Modern dark-mode developer portfolio
- Responsive layout for desktop, tablet and mobile
- Sticky glass-effect navigation bar
- Mobile hamburger navigation
- Smooth scrolling between sections
- Active navigation state based on the visible section
- Scroll progress indicator
- Scroll reveal animations
- Reduced-motion accessibility support
- Interactive project cards with hover effects
- Skills displayed as reusable cards and tags
- Services section
- Contact section with email and social links
- Download CV button
- CSS-only visual project mockups — no image assets required
- Semantic HTML structure
- SEO-friendly title and description
- Easy-to-customize CSS variables
- Clean, readable Vanilla JavaScript
- No npm installation required

---

## 📁 Project Structure

```text
devfolio-portfolio-template/
│
├── index.html
├── style.css
├── script.js
├── README.md
│
└── assets/
    └── cv.pdf          ← replace the included placeholder with the real CV
```

> A valid placeholder `assets/cv.pdf` is included so the download link never points to a missing local file. Replace it with the client's real CV before delivery.

---

## 🚀 Quick Start

### Option 1 — Open locally

1. Download or clone the project.
2. Open the project folder.
3. Open `index.html` in your browser.

That's it. No installation is required.

### Option 2 — VS Code

Open the folder in Visual Studio Code and use any local development server extension such as Live Server.

---

## 🧩 Customization Guide

### 1. Change your name

Open `index.html` and search for:

```html
Alex Morgan
```

Replace it with the client's real name.

Also change:

```html
DevFolio
```

to the desired brand or personal name.

---

### 2. Change the role

The Hero contains a live typing effect. Edit the words in `script.js` to match the portfolio owner's roles.

Search for:

```text
Full-Stack Developer
```

You can replace it with:

- Frontend Developer
- Backend Developer
- Software Engineer
- Full-Stack Developer
- UI Engineer

The JavaScript file also contains the rotating typing-effect words.

---

### 3. Change typing-effect words

Open `script.js` and find:

```js
const words = [
  "Full-Stack Developer",
  "Web Developer",
  "UI Engineer",
  "Problem Solver"
];
```

Replace these values with the roles you want.

To display the effect in the HTML, add:

```html
<span data-typing></span>
```

to the element where the rotating text should appear.

---

### 4. Change the accent color

Open `style.css` and edit:

```css
--accent: #9cff4f;
```

For example:

```css
--accent: #70d6ff;
```

The main colors are stored at the top of the CSS file inside `:root`, so the visual identity can be changed from one place.

---

### 5. Add your CV

Create this folder:

```text
assets/
```

Then put the client's CV inside it as:

```text
assets/cv.pdf
```

The existing Download CV button will automatically download it.

---

### 6. Edit projects

Each project is an `<article class="project-card">` inside the Projects section.

Update:

- Project number
- Project type
- Project name
- Description
- Technology tags
- Preview URL

For example:

```html
<a href="https://your-project.com" target="_blank" rel="noopener">
  ↗
</a>
```

Replace the current `#contact` links with the actual project URLs.

---

### 7. Add real project images

The template currently uses CSS-generated mockups, so it works without external image files.

If you want real screenshots, replace the contents of a `.project-image` element with an image:

```html
<img src="assets/project-1.jpg" alt="Project screenshot">
```

Recommended image size:

```text
1600 × 1000 px
```

Use compressed WebP or optimized JPG/PNG files for better performance.

---

### 8. Update contact information

Search for:

```text
hello@example.com
```

Replace it with the client's email.

Also update:

- GitHub
- LinkedIn
- X / Twitter

inside the Contact section.

---

## 🎨 Design System

The project uses a centralized CSS variable system.

Main variables:

```css
--bg
--bg-soft
--card
--card-hover
--text
--muted
--line
--accent
--blue
--max
--radius
```

This makes it easy to create different versions of the template for different clients without rewriting the entire stylesheet.

---

## 📱 Responsive Breakpoints

The template includes responsive layouts for:

- Large desktop
- Desktop
- Tablet
- Mobile
- Small mobile screens

The mobile navigation automatically changes into a hamburger menu.

---

## ♿ Accessibility

The project includes several accessibility-friendly details:

- Semantic HTML elements
- Descriptive link labels
- Navigation ARIA label
- Mobile menu `aria-expanded`
- Reduced-motion media query
- Visible focus-compatible controls
- Meaningful image `alt` guidance in the documentation

Before delivering to a client, replace placeholder content with meaningful text and real image alternative descriptions.

---

## 🔍 SEO

The `<head>` contains:

- Page title
- Meta description
- Responsive viewport
- Theme color
- Semantic page structure

For production, replace the placeholder title and description with client-specific SEO content.

You can also add:

- Open Graph tags
- Twitter/X card metadata
- Favicon
- Canonical URL
- Structured data / JSON-LD

---

## 🌐 Deployment

Because this is a static website, it can be deployed on almost any static hosting provider.

Compatible options include:

- GitHub Pages
- Netlify
- Vercel
- Cloudflare Pages
- Any standard web hosting with HTML/CSS/JS support

No backend server is required for the template itself.

---

## ⚠️ Before Client Delivery

Use this checklist:

- [ ] Replace the name
- [ ] Replace the bio
- [ ] Replace the job titles
- [ ] Replace skills
- [ ] Replace all three project examples
- [ ] Add real project URLs
- [ ] Add the real CV
- [ ] Replace email address
- [ ] Replace social media links
- [ ] Add real profile/project images if needed
- [ ] Add favicon
- [ ] Update page title
- [ ] Update meta description
- [ ] Test every navigation link
- [ ] Test the mobile menu
- [ ] Test the CV download
- [ ] Test all external links
- [ ] Test on Chrome, Firefox and Safari
- [ ] Test on mobile and tablet
- [ ] Run a final spelling/content review

---

## 💼 Commercial Use

This project is structured as a reusable portfolio template.

For a client project, customize the visual identity, copy, links, projects and assets before delivery.

If you are selling this template, define your own license terms and clearly communicate whether the buyer receives:

- Single-project usage
- Unlimited personal usage
- Commercial usage
- Redistribution rights

---

## 🛠 Technologies

- HTML5
- CSS3
- Vanilla JavaScript
- CSS Grid
- Flexbox
- Intersection Observer API
- Google Fonts

No framework is required.

---

## 📄 License

Add your preferred license before publishing commercially.

Example:

```text
Copyright © 2026 Your Name.
All rights reserved.
```

---

## 👨‍💻 Author

Replace this section with your own information:

**Your Name**  
Full-Stack Developer

- GitHub: https://github.com/
- LinkedIn: https://www.linkedin.com/
- Portfolio: https://example.com/

---

## ⭐ Final Note

This template is intentionally designed to be a **real usable starter project**, not just a visual demo.

The HTML, CSS and JavaScript are separated cleanly, the layout is responsive, the navigation is interactive, and the project can be deployed as a static website without installing a framework or running a build command.
