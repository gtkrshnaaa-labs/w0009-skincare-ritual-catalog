# Product Requirements Document: Dewpoint Skin Rituals

- Repository: `w0009-skincare-ritual-catalog`
- Concept: Clean skincare catalog
- Owner: gtkrshnaaa
- Status: Implemented (v1)
- Design direction: Pure crisp monochrome light

## 1. Product Summary
Dewpoint is a design stock catalog for a clean skincare brand. It emphasizes simple product comparison, ingredient transparency, routine building, favorites, and a compact cart drawer without marketplace noise.

## 2. Goals
- Make product ingredients and usage steps easy to understand.
- Help visitors filter products by skin type and routine step.
- Offer a lightweight routine builder and saved routine summary.
- Keep the interface calm, clinical, and uncluttered.

## 3. Non-Goals
- No medical advice, diagnosis, or treatment claims.
- No live inventory or subscription billing.
- No user accounts or order history backend.

## 4. Target Audience
Skincare newcomers and routine-focused shoppers who want clear, minimal product information.

## 5. Brand and Visual Direction
Pure crisp monochrome light theme: white and soft gray surfaces, obsidian type and buttons, hairline borders, rounded cards, and DM Sans typography with generous spacing.

## 6. Routes and Information Architecture
| Route | Purpose |
| --- | --- |
| `index.html` | Home with hero, featured products, routine teaser, and journal preview |
| `pages/products.html` | Product catalog with skin type and step filters |
| `pages/products/<slug>.html` | Product detail with ingredients, usage, and pairing |
| `pages/routines.html` | Morning and evening routine builder |
| `pages/journal.html` | Ingredient and routine journal index |
| `pages/about.html` | Brand approach and contact details |

## 7. Content Model
- Product: name, slug, step, skin type, texture, ingredients, usage, size, price, pairing.
- Routine step: period, order, product, optional flag, note.
- Journal post: title, slug, category, date, excerpt, body, related product.

## 8. MVP Features
- Product catalog with live search and step filters.
- Product detail pages with ingredient and routine pairing blocks.
- Routine builder saved to localStorage.
- Favorites and cart drawer with quantity controls and checkout toast.

## 9. Future Features
- Skin concern guides.
- Refill and travel size comparison.
- Printable routine card.

## 10. Interaction and State
- Storage keys: `dewpoint-cart`, `dewpoint-favorites`, `dewpoint-routine`.
- Step filters update counts and reset with one action.
- Dialogs trap focus and restore focus on close.

## 11. Accessibility and Performance
- Semantic landmarks, skip link, visible focus rings, and live status messages.
- Product images compressed, dimensioned, and centered in media tiles.
- Axe and Playwright checks required after implementation.

## 12. Technical Constraints
- Static HTML, modular CSS, classic deferred JavaScript through `window.DewpointApp`.
- Works from `file://` and the unprivileged nginx container.
- Deploy scripts enforce dynamic 50% host CPU and memory caps.

## 13. Scaffold Status
The repository contains this PRD, themed shell, placeholder routes, Docker config, and lifecycle scripts. Product data, routine logic, content, and tests come later.

## 14. Implementation Status
All PRD routes, data models, interactions, Three.js item renders, automated Playwright checks, and verification evidence are implemented in v1.
