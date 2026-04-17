# Utah Photography Co. &mdash; SEO Site

Static, SEO-optimized site for [utahphotoco.com](https://utahphotoco.com).

## What's included

- **Pages**: home, weddings, engagements, portraits, families, gallery, about, contact, 404
- **Technical SEO**:
  - Per-page `<title>`, `meta description`, `canonical`, Open Graph + Twitter Card tags
  - `robots.txt`, `sitemap.xml` (with image extensions), `humans.txt`, `site.webmanifest`
  - Structured data: `LocalBusiness`, `WebSite`, `Service`, `FAQPage`, `BreadcrumbList`, `ImageGallery`, `ContactPage`, `AboutPage`
  - Geo meta tags (Salt Lake City coordinates)
  - Semantic HTML, breadcrumbs, descriptive alt text
  - Preload + `fetchpriority="high"` on the LCP hero image
- **Targeted keywords**: Utah wedding photographer, Salt Lake City wedding photographer, Park City wedding photographer, Utah engagement photographer, Utah portrait photographer, Utah family photographer, plus location-modified long tails (Bonneville Salt Flats, Antelope Island, Wasatch, Zion, Moab, etc.)

## Recommended next steps

1. **Optimize images.** The included engagement photos are 2&ndash;9&nbsp;MB. Generate WebP/AVIF derivatives at 800w / 1200w / 1600w and add `srcset`/`sizes`. Suggested toolchain: `sharp-cli` or `squoosh-cli`.
2. **Replace placeholder business data.** Update phone (`+1-801-555-0100`), email, social URLs, and street address in the `LocalBusiness` JSON-LD on every page.
3. **Update form action.** `contact/index.html` posts to a placeholder Formspree endpoint &mdash; replace with your real handler.
4. **Add real favicons.** Generate `favicon.ico`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `maskable-512.png` and drop them in `/assets/`.
5. **Verify ownership** in Google Search Console and Bing Webmaster Tools, then submit `https://utahphotoco.com/sitemap.xml`.
6. **Set canonical host.** Decide whether `utahphotoco.com` or `www.utahphotoco.com` is canonical and add a 301 redirect from the other at the host/CDN level.
7. **Performance.** Serve over HTTPS with HTTP/2 or HTTP/3, cache static assets aggressively (`Cache-Control: public, max-age=31536000, immutable` on `/assets/` and `/images/`), and enable Brotli.

## Local preview

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Structure

```
.
&boxvr;&boxh; index.html
&boxvr;&boxh; 404.html
&boxvr;&boxh; weddings/index.html
&boxvr;&boxh; engagements/index.html
&boxvr;&boxh; portraits/index.html
&boxvr;&boxh; families/index.html
&boxvr;&boxh; gallery/index.html
&boxvr;&boxh; about/index.html
&boxvr;&boxh; contact/index.html
&boxvr;&boxh; sitemap.xml
&boxvr;&boxh; robots.txt
&boxvr;&boxh; humans.txt
&boxvr;&boxh; site.webmanifest
&boxvr;&boxh; assets/
&boxv;   &boxvr;&boxh; css/styles.css
&boxv;   &boxvr;&boxh; js/main.js
&boxv;   &boxur;&boxh; favicon.svg
&boxur;&boxh; images/engagements/...
```
