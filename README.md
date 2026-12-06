# DifferentIQwebs

Static website: index.html (HTML and CSS, no JavaScript), three WebP screenshots (work-1/2/3.webp), _headers, robots.txt, sitemap.xml.

## Contact and review forms (FormSubmit)
Both forms post to FormSubmit, which emails the messages to the address in the form action. No phone number is shown on the site.
1. After deploying, send one test message from each form. FormSubmit emails you once to confirm your address. Click the link.
2. In that email FormSubmit gives you a random alias. In index.html, replace zarig7021&#64;gmail.com inside both form action URLs with the alias, so bots cannot read your address from the page source.
3. Spam protection: captcha (on by default), a hidden honeypot field, and a blocklist that rejects messages containing links.
4. Reviews arrive by email. To publish one you approve, copy the review template in the comment inside the #testimonials block in index.html.

## Before going live
- Replace YOUR-DOMAIN with your real domain in every file at once: `grep -rl YOUR-DOMAIN . | xargs sed -i "s/YOUR-DOMAIN/yourdomain.com/g"` (index.html, robots.txt, sitemap.xml, .well-known/security.txt).
- Add your name and photo to the About section.

## Deploy (free)
Push this folder to a GitHub repo. In Cloudflare, create a new project from that repo, leave the build command empty and set the output directory to the repo root. The _headers file adds the security headers.

## Checks
.github/workflows/check.yml runs Lighthouse (mobile) on every push and fails if performance, accessibility, best practices or SEO drop below 90.

## Sample page
demo-law.html is a fictional law-firm sample you can show to clients. It is marked noindex so search engines skip it. Replace it with real work when you have it.

## Update
The long "What is a page" section was removed and the FAQ cut to 6 questions. The orbit and reviews section are back, with a pastel background. The AI-visibility section and service were removed.

## Google Search Console (after deploy)
1. Open search.google.com/search-console, click Add property, choose Domain and enter your domain. Copy the TXT record and add it in Cloudflare DNS. (Alternative: choose URL prefix, pick the HTML tag method and paste the meta tag where the comment sits in the head of index.html.)
2. Sitemaps menu: submit `sitemap.xml`.
3. URL Inspection: paste your home URL and click Request indexing.
4. Bing Webmaster Tools: import the site from Google Search Console.
5. Create a free Google Business Profile if you serve a local area.
6. Files for search: robots.txt, sitemap.xml, canonical link, Open Graph tags and JSON-LD (ProfessionalService) are in place. 404.html is the error page. demo-law.html stays noindex and out of the sitemap.

## Sample sites
demo-law, demo-restaurant, demo-clinic, demo-shop, demo-portfolio, demo-startup, demo-school and demo-finance are fictional samples, each linked from its card in index.html. All are noindex and not in the sitemap.

## Logo
favicon.svg (the original logo) is the browser icon and apple-touch icon, logo.svg is a 512px copy for social profiles and Google.

## Domain
Live at https://differentiqwebs.github.io/ (GitHub user site, repo named differentiqwebs.github.io). If you later buy a custom domain, replace differentiqwebs.github.io in index.html, robots.txt, sitemap.xml and .well-known/security.txt.
