# securepass

Professional client-side password generator with Graphitek branding.

## 📦 What it is

- **100% client-side**: Runs entirely in the browser. No server, no backend, no data sent.
- **Web Crypto API**: Uses `window.crypto.getRandomValues()` for cryptographically secure randomness.
- **10 languages**: English, Spanish, French, German, Italian, Portuguese, Dutch, Polish, Japanese, Chinese.
- **AdSense monetizable**: 4 ad slots configured (header banner + 2 side rails + footer banner).
- **Static & free**: No database, no cost of server, deployable anywhere (GitHub Pages, Vercel, VPS).

## 🚀 Live Demo

- **https://securepass.click**
- **GitHub**: https://github.com/gabrielcarrerasalbiol/securepass

## 📸 Screenshots

- <img src="https://raw.githubusercontent.com/gabrielcarrerasalbiol/securepass/main/screenshot.png" alt="Secure Password Generator" width="400"/>

## 🛠️ Tech Stack

- **HTML5 / CSS3**: Dark theme, responsive grid
- **Vanilla JavaScript**: No frameworks, no dependencies. Pure Web Crypto API.
- **Responsive**: Mobile-first, collapses side rails on < 1000px.
- **SEO**: Meta tags, JSON-LD FAQ schema, robots.txt, sitemap.xml, Google Site Verification.
- **Google Tag Manager**: GTM-W3M7RJCJ

## 📱 Supported Languages

| Language | Code | Flag |
|----------|------|------|
| **EN** | `en` | 🇺🇸 |
| **ES** | `es` | 🇪🇸 |
| **FR** | `fr` | 🇫🇷 |
| **DE** | `de` | 🇩🇪 |
| **IT** | `it` | 🇮🇹 |
| **PT** | `pt` | 🇵🇹 |
| **NL** | `nl` | 🇳🇱 |
| **PL** | `pl` | 🇵🇱 |
| **JA** | `ja` | 🇯🇵 |
| **ZH** | `zh` | 🇨🇳 |

## 📦 Features

- Cryptographically secure randomness via `crypto.getRandomValues()`
- Entropy readout in bits + strength rating (Weak/Fair/Good/Strong)
- Copy to clipboard (with fallback for older browsers)
- Language selector (persists in localStorage + URL `?lang=` )
- AdSense ad slots (4 total: header banner, 2 side rails, footer banner)
- FAQ section with collapsible details
- Full responsive design (mobile & desktop)
- No cookies, no tracking, no server involvement

## 📜 License

- Copyright (c) 2026 Gabriel Carreras Albiol
- This project is [MIT](https://opensource.org/licenses/MIT) licensed

---

_Built with ❤️ by Gabriel Carreras Albiol_

---

_Despliegue: `securepass.click` (VPS Hetzner 62.238.38.25, nginx + Traefik + Let's Encrypt)_