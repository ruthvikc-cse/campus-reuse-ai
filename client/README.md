# Frontend Architecture — Campus ReUse AI (`client/`)

The client layer provides a responsive, single-page student marketplace built with HTML5, CSS3, and modular JavaScript, connected directly to Supabase and the Campus ReUse AI backend.

## File Structure

| File | Responsibility |
| :--- | :--- |
| `index.html` | Main marketplace layout, navigation bar, category filters, listing grid, Sell modal, and AI Assistant drawer |
| `styles.css` | Responsive styling, card layouts, modal transitions, and mobile-friendly breakpoints |
| `config.js` | Category definitions and environment-aware `API_BASE_URL` switching between `localhost:5000` and Render |
| `app.js` | Supabase authentication (sign up/login), listing creation, category filtering, and live feed rendering |
| `ai.js` | Floating AI chatbot widget, natural-language AI Search, AI Price Brief estimator, and listing generator |

## Key Frontend Features
* **Category Browsing:** Filter pre-owned campus items across Study Tools, Electronics, Mobiles, and Accessories.
* **Smart AI Assistant:** Floating drawer supporting product discovery, resale price estimation in ₹ (INR), and description generation.
* **Student Authentication:** Email-based login and registration powered by Supabase Auth.
