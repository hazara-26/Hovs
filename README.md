# House of VS (HOVS) - Website

A single-page, mobile-friendly website for House of VS (HOVS), a wedding films and
photography studio. It is plain HTML, CSS and JavaScript, so there is nothing to install or build.

## Open the site

- Double-click `index.html` to view it in a browser, or
- Upload the whole folder to any web host (Netlify, Vercel, GitHub Pages, cPanel, etc.).

The site uses Google Fonts (Cormorant Garamond and Montserrat). Without internet access it
falls back to standard serif and sans-serif fonts.

## Update the content

| What | Where |
| --- | --- |
| Phone, email and Instagram links | `index.html`, the "Book your date" section. Search for `+910000000000` and `hello@houseofvs.com` and replace them. |
| Portfolio photos | `assets/work-1.jpg` to `assets/work-5.jpg`. Keep the same file names, or update the `src` values in `index.html`. Full-resolution photos look sharpest. |
| Logo | `assets/logo.svg` |
| Services, packages, process steps | The matching sections in `index.html` |
| Colours and fonts | The `:root` block at the top of `css/styles.css` |

Photos in the current build were cropped from the Instagram screenshot. For the best quality,
replace them with the full-resolution originals. Keep the portrait ratio of about 3:4 for the
grid tiles.

## Enquiry form

The form checks the fields in the browser. When it is valid, it opens the visitor's email app
with the details already filled in, addressed to the studio email. This needs no server.

To receive enquiries directly (inbox, WhatsApp or a CRM), replace the `setTimeout` block at the
bottom of the `submit` handler in `js/main.js` with a request to your endpoint, such as Formspree,
Google Apps Script or your own backend.

## Notes

- Packages are priced per event. The page says "Contact us for a detailed quotation". Add
  your own figures if you want to publish starting prices.
- The page includes no testimonials. Add real client quotes in the "Story" section when you have them.
- The custom cursor appears only on desktop with a mouse. Animations are turned off for visitors
  who have reduced-motion enabled in their system settings.
