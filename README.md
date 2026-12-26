<div align="center">

# HTTP Security Headers Checker

**Test any website for missing or weak security headers and get the exact header to add.**

[Check your headers](https://royalplugins.com/tools/http-headers-checker/) · [All free tools](https://royalplugins.com/tools/) · [GuardPress](https://royalplugins.com/guardpress/)

</div>

---

Security headers tell browsers what your pages may load, whether other sites may frame them, and to insist on HTTPS. They're invisible when you look at a page, so a missing one is easy to overlook. This free checker finds the gaps.

## Eight headers, scored on their values

| Header | What it controls |
|---|---|
| Content-Security-Policy | Where scripts, styles and other files may load from |
| Strict-Transport-Security | HTTPS on future visits |
| X-Frame-Options | Whether other sites can embed your pages |
| X-Content-Type-Options | Guessing of file types |
| Referrer-Policy | How much of your address is passed to other sites |
| Permissions-Policy | Camera, microphone, location and similar features |
| Cross-Origin-Opener-Policy | Separation from other browser windows |
| X-XSS-Protection | A legacy filter for older browsers |

Being present isn't enough for full marks: a short HSTS lifetime or a loose content policy lowers the score.

## How to use it

1. Enter an address in the [headers checker](https://royalplugins.com/tools/http-headers-checker/).
2. Look for headers marked Missing or Misconfigured.
3. Copy the suggested value into your server, CDN or security plugin, then test again.

## Questions

**Where does the check run?**
On our server. It requests the page you enter, follows any redirects and reads the response headers.

**Can I add these without editing server files?**
Yes, on WordPress. [GuardPress](https://royalplugins.com/guardpress/), a paid plugin, has settings for seven of the eight. Cross-Origin-Opener-Policy has to be set elsewhere.

## About this repository

A landing page for the free checker, with no code to install or build. Use the tool on royalplugins.com.

---

More from Royal Plugins: [GuardPress](https://github.com/royalplugins/guardpress) · [SSL checker](https://github.com/royalplugins/ssl-checker) · [WordPress security scanner](https://github.com/royalplugins/wordpress-security-scanner) · [Hardening checklist](https://github.com/royalplugins/wordpress-hardening-checklist) · [Royal MCP](https://github.com/royalplugins/royal-mcp)
