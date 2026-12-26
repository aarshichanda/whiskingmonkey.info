# WhiskingMonkey.info

**Independent e-journal by WhiskingMonkey**, publishing practical guides on digital marketing, AI, automation and professional learning for small businesses, founders and working professionals.

**Live site:** https://whiskingmonkey.info  
**Contact:** hello@whiskingmonkey.info

---

## What is on the site

- **The E-Journal** — weekly issues on marketing, AI and automation.
- **The Sunday Pick** — free weekly newsletter recommending one course.
- **Course picks** — honest recommendations with real prices, including who should skip each course.
- **eBooks** — coming in January.

---

## Tech stack (currently in use)

| Layer | Technology |
|---|---|
| CMS | WordPress |
| Theme | Custom theme built for this site (whiskingmonkey-info), no page builder |
| Theme code | PHP, HTML, CSS, vanilla JavaScript |
| Hosting | BigRock WordPress Hosting |
| Domain | whiskingmonkey.info |
| Email | Titan Email (hello@whiskingmonkey.info, info@whiskingmonkey.info) |
| Newsletter | Kit (formerly ConvertKit), inline form embedded on the homepage |
| SEO | Yoast SEO |
| Permalink structure | Post name |

---

## Theme structure

```text
whiskingmonkey-info/
├── style.css        Theme header and all site styles
├── functions.php    Theme setup, course data, email replacement filter
├── front-page.php   Custom homepage: hero, E-Journal, courses, Sunday Pick
├── header.php       Site header and navigation
├── footer.php       Footer links and contact email
├── single.php       Single journal issue
├── page.php         Static pages (About, Contact, Privacy, Affiliate Disclosure)
├── archive.php      Category and archive listing
├── search.php       Search results
├── index.php        Fallback listing
├── 404.php          Not found page
└── assets/
    └── main.js      Homepage interactions
```

---

## Updating the theme

1. WordPress dashboard → Appearance → Themes → Add New Theme → Upload Theme.
2. Choose the theme zip.
3. Select Replace current with uploaded.
4. The version number in style.css is bumped on every release.

---

## Editorial policy

- Recommendations are based on usefulness, not commission.
- Affiliate relationships are disclosed on the Affiliate Disclosure page.
- Real prices are shown, including free options where they exist.
- No daily spam: one newsletter a week.

---

## Built by

**WhiskingMonkey** — a founder-led digital strategy and technology venture.
