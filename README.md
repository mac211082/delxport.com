# DELxPort — "Just Live Trade"

Static export-trade website. No build step. Current version: **v8 (4 Dec 2026)** — see CHANGELOG.md.

## Pages
- index.html — home
- delxport-rice / pulses / spices / fresh / groceries / hotels / private-label .html — product pages
- about.html — company details and request-a-quote form
- blog.html + blog-*.html — blog index and 36 posts (English)
- ar/ fr/ ru/ es/ de/ ms/ — the site (home, product pages, company page) plus translated blog posts and a blog index, per language
- desk.html, admin.html, firebase-config.js — buyer price desk and admin console
- sitemap.xml, robots.txt, netlify.toml

## Deploy (Netlify via GitHub)
Upload the contents of the release zip to the repo's main branch; Netlify deploys automatically.
Publish directory and clean-URL redirects are set in netlify.toml.
