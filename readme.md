# .htaccess — web-eau.net

Optimised .htaccess for Joomla 6 on LiteSpeed / Apache (PlanetHoster).

## What's included
- Brotli + Deflate compression (single consolidated block)
- Cache-Control with `immutable` for versioned assets (CWV gain)
- HTTP security headers (X-Frame-Options, CSP, Referrer-Policy)
- WordPress paths blocked with 410 Gone
- AI bots and malicious scrapers blocked (~100 User-Agents)
- Canonical www → non-www redirect (HTTPS)
- HSTS ready (commented — uncomment after SSL validation)
