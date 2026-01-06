# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Vite-based Single Page Application (SPA) for "NeuroLink" - a fictional brain-computer interface company. The project uses vanilla JavaScript with no frontend framework.

## Commands

```bash
# Development server (http://localhost:5173)
npm run dev

# Production build
npm run build

# Preview production build
npm run preview
```

All commands should be run from `vite-spa-boilerplate/`.

## Architecture

### File Structure
- `vite-spa-boilerplate/index.html` - Entry HTML with app mount point (`#app`)
- `vite-spa-boilerplate/src/main.js` - Main JavaScript entry point
- `vite-spa-boilerplate/src/style.css` - All styles (luxury gold/cream theme)

### Component Pattern
Components are plain JavaScript functions that return HTML template strings:

```javascript
function Header() {
  return `<header>...</header>`
}
```

All components are rendered in `initApp()` which concatenates them into `#app`.

### Routing
Hash-based SPA router (`Router` class in main.js):
- Listens to `hashchange` events
- Updates active nav link styling
- Smooth scrolls to corresponding section by ID

### Initialization Flow
1. `DOMContentLoaded` triggers `initApp()`
2. `initApp()` renders all section components
3. `initScrollEffects()` - header background on scroll
4. `initMobileMenu()` - hamburger menu toggle
5. `initAnimations()` - IntersectionObserver for scroll animations
6. `router.navigate()` - handles initial route

### CSS Architecture
- CSS variables in `:root` for theming (gold palette, typography, spacing)
- BEM-lite naming convention
- Responsive breakpoints: 1024px, 768px, 480px
- Supports `prefers-reduced-motion`
