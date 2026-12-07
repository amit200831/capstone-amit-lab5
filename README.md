# capstone-amit-lab5

# DreamHome — Real Estate Listing Platform

## 1. Project Title & Theme
- **Project Title:** DreamHome — Responsive Real Estate Listing Platform
- **Theme:** Real Estate Listing Platform (Web Dev I Lab Assignment 5)
- **Tech Stack:** Semantic HTML5 & CSS3 (CSS Grid, Flexbox, CSS Variables, Media Queries)

## 2. Sections Implemented
- **Header & Navigation:** Sticky header with custom SVG house logo, brand name, internal anchor links (`Properties`, `Agents`, `Why Us`, `Blog`, `Contact`), and an accessible "Skip to main content" link.
- **Hero Banner & Search Filter Bar:** Full-width banner with a fade-slide keyframe animation and an overlapping property filter bar (Location, Price, Bedrooms, Property Type, Search CTA).
- **Latest Properties Grid:** 6 responsive property cards displaying listing badges (`For Sale` / `For Rent`), pricing, location, and room/area specifications.
- **Featured Agents:** 3-column agent showcase featuring circular profile avatars, titles, and specializations (`John Carter`, `Emily Stone`, `Michael Lee`).
- **Why Choose Us & Stats Banner:** 4-column value proposition cards (`Trusted Experts`, `24/7 Support`, `Wide Selection`, `Best Deals`) paired with a high-contrast metrics banner (`1,200+ Properties Sold`, `350 Happy Clients`, `15 Years Experience`, `30 Expert Agents`).
- **Latest Blog Posts:** 3-column editorial grid featuring market insights and homebuying tips.
- **Inquiry / Contact Form:** Accessible contact section with required form inputs, labels, dropdown selector, and validation.
- **Footer:** Flexbox footer with quick navigation links, inline SVG social media icons, and copyright notice.

## 3. Breakpoints & Layout Techniques
- **Layout Techniques:** CSS Flexbox is used for the navigation bar, card spec rows, and footer alignment; CSS Grid is used for the search filter bar, property cards, agent cards, feature cards, stats banner, and blog cards. Custom CSS properties (`:root`) manage colors, shadows, and transitions.
- **Desktop (`>= 1024px`):** Multi-column grids (3-column and 4-column layouts) and horizontal 5-column search bar.
- **Tablet (`<= 1024px`):** 4-column grids adapt to 2 columns; search filter bar wraps into a 2-column grid.
- **Mobile (`<= 768px` & `<= 480px`):** Header items stack vertically, all card grids collapse into a single-column layout, and typography scales proportionally.

## 4. How to Run / View Locally
1. Clone or download the repository folder (`capstone-amit-lab5`).
2. Open `index.html` directly in any modern web browser (Chrome, Edge, Firefox, Safari) or run via VS Code Live Server.
3. *(Optional)* Deploy via GitHub Pages by enabling Pages from the `main` branch in repository settings.
