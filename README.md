# Cropped Services website v1

A static, responsive website for croppedservices.co.uk.

## Files

- `index.html` – main website
- `privacy.html` – UK-focused privacy notice
- `styles.css` – complete responsive design
- `script.js` – mobile navigation, reveal effects and mailto contact form
- `social-preview.png` – Open Graph social sharing image
- `favicon.svg`
- `robots.txt`
- `sitemap.xml`

## Important checks before launch

1. Create or confirm the mailbox `hello@croppedservices.co.uk`.
2. Resolve the current Companies House proposal to strike off before submitting the Anthropic application.
3. Confirm that the wording “AWS Partner Network member” matches your current AWS Partner status.
4. Download the authorised AWS Partner badge from AWS Partner Central if you want to display it. Do not copy an AWS logo from the web.
5. Do not add an Anthropic or Claude partner badge unless Cropped has been accepted and the programme permits its use.
6. Review the privacy notice against the final email, analytics and hosting setup.
7. Test the contact form on the devices and browsers you use.

## Preview locally

From this folder run:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Hosting

This site can be uploaded directly to:
- GitHub Pages
- AWS Amplify Hosting
- Amazon S3 with CloudFront
- Cloudflare Pages
- Netlify

No build command or package installation is required.
