# Boliye marketing website

Static site for the platform (Inferex Pvt Ltd): plain HTML, one stylesheet, a few lines of JavaScript, no build step and no external fonts or scripts.

- `index.html` is the home page (hero, languages, why, how it works, features, use cases, trust, pricing, about, FAQ). "Get started" buttons go to the sign-in page (`https://app.boliye.world/login.html`), which has "Create an account"; `vercel.json` redirects `/start` there too, so `start.html` is only seen in local preview.
- `assets/logo-ripple.svg` is the mark used in the header, footer and hero card (a light vector redraw of the ripple logo). Graphics elsewhere are inline SVG and CSS. The wordmark is text in the page.
- Preview: `cd website && python3 -m http.server 5190`, then open http://127.0.0.1:5190/.
- The "Sign in" links point at the dashboard (`https://app.boliye.world/login.html`). If the site and the dashboard end up on different addresses, change those links (search for `boliye.world`).

Owner's decision (2026-12-03): the platform is live, any business can register and launch within 5 minutes, and the site does not mention business KYC. The hero line "22 Indian languages supported · Low latency · Human-like conversations" is the owner's wording. Claims are otherwise limited to what the product does and what was tested (see the main README); there are no customer logos, testimonials or statistics.
