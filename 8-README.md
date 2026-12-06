# NABD — clinic design demo (static build)

A design concept for a cardiac-surgery clinic site, published as a static build on GitHub Pages.

**This is a demo, not a live clinic.** The doctor's name, qualifications and experience are
placeholders the clinic must supply, and the portrait is a sample image. Nothing here is medical
advice and nothing here is presented as a real operating clinic.

- `/` home, `/services`, `/doctor`, `/booking`, `/info`, `/contact`, `/admin` (demo dashboard), `/brand`
- Arabic and English, real RTL switching
- Booking form posts to a trial Supabase table (insert-only key) and reports a real failure rather than a fake success
- Kept out of search engines: `robots.txt` disallows all, and every page carries a `noindex` meta tag

The animated background is CSS and SVG only, so it runs without WebGL.
