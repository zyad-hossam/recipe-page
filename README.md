# Frontend Mentor - Recipe page solution
 
This is my solution to the [Recipe page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/recipe-page-KiTsR8QQKm).
 
## Table of contents
 
- [Overview](#overview)
- [My process](#my-process)
- [Author](#author)
## Overview
 
### Screenshot
 
![Screenshot of my recipe page](./screenshot.jpg)
 
### Links
 
- Solution URL: [GitHub repository](https://github.com/zyad-hossam/REPO-NAME)
- Live Site URL: [Live site](https://zyad-hossam.github.io/REPO-NAME/)
## My process
 
### Built with
 
- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Local fonts with `@font-face`
- Mobile-first workflow
### What I learned
 
- Choosing elements by meaning, such as ordered and unordered lists, `strong`, and a table with row headers
- Loading local font files and choosing matching fallback fonts
- Styling only the list bullets and numbers with `::marker`:
```css
.instructions li::marker {
  color: var(--Brown800);
  font-weight: 700;
}
```
 
- Removing the line under the last table row with `:last-child`:
```css
tr:last-child {
  border-bottom: none;
}
```
 
- Using a media query to change the layout on wider screens
### Continued development
 
I want to keep practicing responsive CSS units, spacing and semantic HTML.
 
### Useful resources
 
- [MDN Web Docs](https://developer.mozilla.org) - A reference for HTML and CSS.
### AI Collaboration
 
I used Claude as a learning assistant. I wrote and updated my project code while it reviewed my HTML and CSS, explained concepts and pointed out mistakes. It also gave me estimated sizes from the design, color suggestions, step-by-step instructions, short syntax examples, a media query plan with values, and Git commands.
 
## Author
 
- Zeyad Hossam
- GitHub - [@zyad-hossam](https://github.com/zyad-hossam)
 