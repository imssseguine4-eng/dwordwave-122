# Zenith Deals - Static Blog

This project is a fully responsive, static blog website built with pure HTML and CSS. It's designed to be a platform for discovering the latest supermarket offers, modeled after the example provided.

## Project Overview

The blog is built with a mobile-first approach and uses modern CSS features like Flexbox and Grid for layout. It is lightweight, fast, and ready for deployment on any static hosting platform.

### Design & Theme Choices
- **Blog Name:** Zenith Deals
- **Theme:** Zenith (A clean, modern design with a professional blue and gray color palette)
- **Font:** Poppins (imported from Google Fonts)
- **Tone of Voice:** Professional & Authoritative

### Features
- **Fully Responsive:** Adapts to all screen sizes, from mobile phones to desktops.
- **SEO Optimized:** Uses semantic HTML tags (`<header>`, `<nav>`, `<main>`, `<article>`, `<aside>`, `<footer>`), proper heading structure, and meta tags for each page.
- **Cross-Browser Compatible:** Styled to work consistently across modern web browsers.
- **No Dependencies:** Built with only HTML5 and CSS3. No JavaScript, frameworks, or libraries are used.
- **Structured Content:** Features a homepage, sub-pages (Offers, About, Contact), and dedicated article pages organized by category.

## File Structure

The project is organized into the following files and directories:

```
/
├── index.html                  # Homepage
├── offers.html                 # Offers overview page
├── about.html                  # About Us page
├── contact.html                # Contact page
├── styles.css                  # All CSS styles
├── README.md                   # This file
│
├── checkers/
│   ├── article-1.html          # Full article for Checkers
│   └── (other article stubs)
│
├── shoprite/
│   ├── article-1.html          # Full article for Shoprite
│   └── (other article stubs)
│
├── pick-n-pay/
│   ├── article-1.html          # Full article for Pick n Pay
│   └── (other article stubs)
│
├── woolworths/
│   ├── article-1.html          # Full article for Woolworths
│   └── (other article stubs)
│
├── spar/
│   ├── article-1.html          # Full article for Spar
│   └── (other article stubs)
│
└── (other category directories...)
```

## Deployment

This static website can be deployed for free on various platforms. Here are a few popular options:

- **Netlify:** Drag and drop the entire project folder into the Netlify deploy UI.
- **Vercel:** Connect your Git repository and Vercel will build and deploy automatically.
- **GitHub Pages:** Push the code to a GitHub repository and enable GitHub Pages in the repository settings.
- **Cloudflare Pages:** Similar to Vercel, connect your Git repository for automated deployments.
- **Surge.sh:** A simple command-line tool for deploying static sites. Run `surge` from the project root.

Simply upload all the files and folders to your chosen hosting provider, and the site will be live.
