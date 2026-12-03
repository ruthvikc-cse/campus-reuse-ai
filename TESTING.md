# End-to-End Testing & Verification — Campus ReUse AI

Verification checklist executed on the live production deployment (`https://campus-reuse-ai-v2.onrender.com`).

## Functional Test Cases

| Test ID | Feature | Input / Action | Expected Result | Status |
| :--- | :--- | :--- | :--- | :--- |
| `TC-01` | Marketplace Feed | Load homepage | Active listings fetch from Supabase and display price, condition, and seller name | Pass |
| `TC-02` | Category Filter | Select `Electronics` or `Study Tools` | Product grid filters matching items cleanly | Pass |
| `TC-03` | AI Chatbot | Send `"Hello"` in Campus ReUse AI drawer | Assistant responds accurately without errors | Pass |
| `TC-04` | AI Product Search | Ask `"earbuds under 1000"` in AI drawer | Queries live Supabase listings and returns matching product cards | Pass |
| `TC-05` | AI Resale Price Brief | Enter `Laptop`, original price `₹50,000`, age `1 year` | Returns realistic INR resale range and suggested listing price | Pass |
| `TC-06` | User Authentication | Sign up / Log in via Supabase Auth | Redirects cleanly to the live Render application | Pass |
