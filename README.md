# AVR Ventures website

Website for AVR Ventures (a venture studio in Bangalore) with its startups and the Uraku Academy training program.

Live address (when hosted): https://avrstartupventures.in

## What is inside

- `index.html` - the whole website (all pages and code are in this one file)
- `assets/` - logos, posters, team photos, certificates and the campus video
- `.htaccess` - tells the server to read the page as UTF-8 (needed on Hostinger and similar hosts)

## How to see it on your computer

Unzip, then double-click `index.html`. It opens in your browser.

## How to put it online

The site is plain HTML, so any static host works:

- **Hostinger or any web host:** upload `index.html`, `assets` and `.htaccess` directly into the `public_html` folder.
- **GitHub Pages (free):** in this repository go to Settings > Pages, choose the `main` branch and the `/ (root)` folder, and save. The site appears at `https://<username>.github.io/<repository-name>/`.
- **Netlify (free):** drag and drop this folder onto netlify.com.

## Forms

The "Apply" and "Share your idea" forms send to a Formspree form, which emails avrstartupventures@gmail.com. The link is the `FORM_ENDPOINT` setting inside the script at the bottom of `index.html`. The forms only send email when the site is hosted online, not when opened from a file on a computer.

## Contacts shown on the site

- WhatsApp: +91 88385 39995
- Email: avrstartupventures@gmail.com
- Instagram: @avr_ventures
- LinkedIn: AVR Startup Studio Ventures

## Pages

1. Home: startups, idea form, campus, team and investors, contact
2. Uraku Academy: the 90-day training program, application form and sample certificates
