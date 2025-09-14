# HTML & CSS Comprehensive Assignment

This repository contains solutions for both questions of the **HTML & CSS Comprehensive Assignment**.

## Repository Structure
```
html-css-comprehensive-assignment/
├── README.md
├── question1-innovatetech/
│   ├── index.html
│   ├── about.html
│   ├── contact.html
│   ├── css/
│   │   └── styles.css
│   └── images/
│       ├── favicon.ico (placeholder)
│       ├── logo.png (placeholder)
│       ├── hero-image.jpg (placeholder)
│       └── team-photos/
│           └── member*.jpg (placeholders)
├── question2-dashboard/
│   ├── dashboard.html
│   ├── css/
│   │   └── dashboard.css
│   └── images/
│       └── user-avatar.png (placeholder)
└── screenshots/
    ├── question1-desktop.png (placeholder)
    ├── question1-mobile.png (placeholder)
    ├── question2-desktop.png (placeholder)
    └── question2-mobile.png (placeholder)
```

## Question 1 – InnovateTech Solutions Website
A fully responsive, semantic, accessible company website demonstrating:
- Semantic HTML5 layout (`header`, `nav`, `main`, `section`, `article`, `aside`, `footer`)
- Responsive navigation (hamburger via pure CSS checkbox hack)
- Flexbox & Grid for components and responsive service cards
- Accessible forms with proper labels, fieldsets, legends, required indicators, focus states
- Mobile-first CSS with breakpoints at 768px and 1024px
- Custom properties, fluid typography (`clamp()`), and modern layout patterns

### Pages
- `index.html` – Hero, services grid, about preview, statistics, footer
- `about.html` – Company history timeline, team, values
- `contact.html` – Contact info, office hours table, advanced inquiry form

### CSS Organization
`styles.css` contains clearly separated sections:
- Reset / Normalize
- Base Styles
- Layout Components
- Navigation
- Page Sections
- Forms
- Responsive Design
- Utilities

## Question 2 – Admin Dashboard
A modern admin dashboard interface showcasing advanced CSS:
- Grid-based shell layout with sticky header & fixed sidebar
- Stats cards, data tables (zebra striping, sticky headers), quick actions form
- Dropdown menus and badges with CSS-only interactivity
- Responsive adaptations for mobile (< 900px collapses sidebar) and small devices
- Custom properties for theme consistency

### File
- `dashboard.html` – Sidebar, header, stats, tables, product form, floating action button
- `dashboard.css` – Variables, layout grid, components, tables, forms, responsive rules

## Accessibility & Best Practices
- Meaningful `alt` attributes (placeholders where images not yet provided)
- Proper heading hierarchy (single `<h1>` per page; descending levels)
- Form semantics with `fieldset` + `legend`
- Focus states and sufficient color contrast for interactive elements
- Descriptive link text and ARIA labels where applicable

## How to View
Open the HTML files directly in a browser, or serve via a lightweight HTTP server for correct relative paths:
- Example (PowerShell):
  ```powershell
  # From repo root
  python -m http.server 8080
  # Visit: http://localhost:8080/question1-innovatetech/index.html
  ```

## Add Real Assets
Replace placeholder images in `question1-innovatetech/images/` and `question2-dashboard/images/` with actual project assets. Keep file names consistent or update HTML references.

## Screenshots
Add responsive screenshots to the `screenshots/` directory to document desktop and mobile layouts for both questions.

## Potential Enhancements (Not required but nice-to-have)
- Dark mode via `prefers-color-scheme`
- Print stylesheet for contact form submissions
- Reduced motion adjustments using `prefers-reduced-motion`
- Additional ARIA roles for dynamic dashboard regions

## License
Educational assignment example – no specific license provided. Add one if distributing.
