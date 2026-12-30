# 42consultingllc.com

Static site for 42 Consulting LLC, served by GitHub Pages from the root of `main`. There is no build step: a push to `main` is a deploy.

| File | What it is |
| --- | --- |
| `index.html` | The whole home page |
| `privacy.html`, `terms.html` | Legal pages |
| `thank-you.html` | Where the contact form lands after a send |
| `styles.css` | All styles, colors at the top |
| `script.js` | Contact form verification |
| `assets/fonts/` | Plus Jakarta Sans and DM Sans, self-hosted |
| `assets/images/clients/` | Client logos |
| `assets/images/og.png` | Link preview image |

## Relationship to askpoh.com

This site sells the consulting work. Poh gets one short strip and a footer link here, and askpoh.com covers the product. The two share a mark, colors and typefaces. The source of askpoh.com is `landing/` in the Deep Thought repository.

## Contact form

The form posts to `https://42ims.com/api/public/contact`. Keep the hidden `source` field set to `42consultingllc.com` and the field names `name`, `email`, `company`, `message` and `_honey`: the server depends on them. It checks the Cloudflare Turnstile token, sends the inquiry to `contact@42consultingllc.com` and redirects to `thank-you.html?requestId=...`. See [SETUP.md](SETUP.md).

Turnstile only accepts the production hostname, so the form cannot be verified from `localhost`.

## Editing

- After a change to `styles.css` or `script.js`, change the `?v=` value in every page that loads it, so browsers fetch the new file.
- To add a client, put the logo in `assets/images/clients/` and add an `<li>` to the list in `#clients`. The list is laid out for ten, with clients we no longer work with at the end. Great Southern Agency uses the OSR (Outdoor Sports and Recreation Insurance) logo, so its name is written under it.
