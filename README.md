# Frontend Mentor - Product preview card component solution

This is a solution to the [Product preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/product-preview-card-component-GO7UmttRfa). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Frontend Mentor - Product preview card component solution](#frontend-mentor---product-preview-card-component-solution)
  - [Table of contents](#table-of-contents)
  - [Overview](#overview)
    - [The challenge](#the-challenge)
    - [Screenshot](#screenshot)
    - [Links](#links)
  - [My process](#my-process)
    - [Built with](#built-with)
    - [What I learned](#what-i-learned)
    - [Continued development](#continued-development)
    - [Useful resources](#useful-resources)
  - [Setup Instructions](#setup-instructions)
  - [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover and focus states for interactive elements

### Screenshot

![Desktop View](images/screenshot-desktop.png)
![Mobile View](images/screenshot-mobile.png)

### Links

- Solution URL: [GitHub Repository](https://github.com/agusalit/product-preview-card)
- Live Site URL: [Live Demo](https://agusalit.github.io/product-preview-card)

## My process

### Built with

- Semantic HTML5 markup
- Sass/SCSS preprocessor
- CSS custom properties (CSS variables)
- Flexbox
- Mobile-first workflow
- Modern CSS units (rem for accessibility)

### What I learned

This project was my first time using **Sass** and it made a huge difference in organizing my CSS! Here are the key things I learned:

**1. Sass Variables and Organization:**
```scss
// Color variables make theming so much easier
$green-primary: hsl(158, 36%, 37%);
$green-secondary: hsl(158, 42%, 18%);

// Font variables for consistency
$font-primary: "Montserrat", sans-serif;
$font-accent: "Fraunces", serif;
```

**2. Mixins for Reusable Code:**
```scss
@mixin flex-center {
  display: flex;
  justify-content: center;
  align-items: center;
}

@mixin button-hover($bg-color) {
  transition: background-color 0.3s ease;
  cursor: pointer;
  
  &:hover {
    background-color: $bg-color;
  }
}
```

**3. Nested Media Queries:**
Being able to write media queries directly inside the component styles made the code much more maintainable:
```scss
.card {
  max-width: 340px;
  
  @media (min-width: 768px) {
    max-width: 600px;
    flex-direction: row;
  }
}
```

### Continued development

I want to continue focusing on:

- **Advanced Sass features** - exploring maps, loops, and more complex functions
- **CSS Grid** - while Flexbox worked great here, I want to master Grid for more complex layouts
- **Component-based architecture** - organizing Sass files in a more modular way
- **Performance optimization** - learning about CSS bundling and optimization
- **Design systems** - creating reusable design tokens and components

### Useful resources

- [Sass Documentation](https://sass-lang.com/documentation) - The official docs were incredibly helpful for understanding functions and mixins
- [CSS Tricks - Sass Style Guide](https://css-tricks.com/sass-style-guide/) - Great guidelines for organizing Sass code
- [MDN - CSS Units](https://developer.mozilla.org/en-US/docs/Web/CSS/length) - Helped me understand when to use rem vs px vs em
- [A Complete Guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) - My go-to reference for Flexbox properties

## Setup Instructions

If you want to run this project locally:

1. Clone the repository
```bash
git clone https://github.com/agusalit/product-preview-card.git
```

2. Install dependencies
```bash
npm install
```

3. Compile Sass (one-time build)
```bash
npm run build
```

4. Or watch for changes during development
```bash
npm run dev
```

5. Open `index.html` in your browser

## Author

- Website - [GitHub Page](https://agusalit.github.io/)
- Frontend Mentor - [@agusalit](https://www.frontendmentor.io/profile/agusalit)
- GitHub - [@agusalit](https://www.github.com/agusalit)