# Meridian Systems Website

The website for **Meridian Systems**: AI-powered IT support and custom AI software development.

It's a simple static site (plain HTML, CSS and JavaScript). There's nothing to install or build, and it can be hosted for free on GitHub Pages.

## Files

```
meridian-systems-website/
├── index.html        # The page: all text and sections
├── styles.css        # Colours, fonts and layout
├── script.js         # Mobile menu, scroll animations, contact form
├── 404.html          # "Page not found" page
├── robots.txt        # Tells search engines they can index the site
├── sitemap.xml       # Helps search engines find the page
├── .nojekyll         # Tells GitHub Pages to serve the files as they are
└── assets/
    ├── logo.png              # Full Meridian Systems logo
    ├── icon.png              # Square logo mark
    ├── favicon.svg           # Browser tab icon
    ├── favicon-32.png
    ├── apple-touch-icon.png  # iPhone home-screen icon
    └── og-image.png          # Preview image for LinkedIn, X, Slack, etc.
```

## Preview it on your computer

Unzip the folder and double-click `index.html`. It opens in your browser.

## Put it on GitHub and publish it (free)

1. Sign in at [github.com](https://github.com) and click **New repository**.
2. Name it, for example `meridian-systems-website`, set it to **Public**, and click **Create repository**.
3. On the new repository page, click **uploading an existing file**.
4. Drag in **everything inside** the unzipped folder, including the `assets` folder, then click **Commit changes**.
5. Go to **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select **main** and **/ (root)**, then click **Save**.
6. After a minute or two, your site is live at `https://<your-username>.github.io/meridian-systems-website/`.

### Using your own domain (optional)

1. In **Settings → Pages → Custom domain**, enter your domain (for example `www.meridiansystems.com`) and save.
2. At your domain provider, add a **CNAME** record pointing `www` to `<your-username>.github.io`.
3. Tick **Enforce HTTPS** once it becomes available.

## Before you go live: things to update

| What | Where |
| --- | --- |
| Email address (`hello@meridiansystems.com`) | `index.html` (contact section and structured data), `script.js` (`CONTACT_EMAIL`) |
| Phone number and city (`[Phone number]`, `[City, State]`) | `index.html`, contact section |
| Pooja's background (`[Add Pooja's background…]`) | `index.html`, About section |
| Website address (`https://www.meridiansystems.com/`) | `index.html` (canonical, `og:url`, `og:image`, structured data), `sitemap.xml`, `robots.txt` |
| Project examples | `index.html`, Selected Work section: replace with real client projects |

### Get contact form messages straight to your inbox

By default, the form opens the visitor's email app with their message filled in. To receive messages directly instead:

1. Create a free account at [formspree.io](https://formspree.io) and make a new form.
2. Copy the form URL it gives you (it looks like `https://formspree.io/f/abc123`).
3. In `script.js`, paste it into `FORM_ENDPOINT`:
   ```js
   const FORM_ENDPOINT = 'https://formspree.io/f/abc123';
   ```

## SEO and AI keywords

The page is set up for search around AI services:

- Page title and meta description focus on **AI-powered IT support** and **custom AI software development**.
- Meta keywords include generative AI, LLM development, AI agents, RAG, machine learning, AI automation, AIOps, NLP, computer vision and more.
- Headings and body text use the same AI terms naturally.
- `schema.org` structured data describes Meridian Systems as a professional service, with its founder and AI areas of expertise.
- Open Graph and Twitter tags give links a branded preview image on LinkedIn, X and Slack.

After the site is live, add it to [Google Search Console](https://search.google.com/search-console) and submit `sitemap.xml` so Google indexes it faster.

## Editing tips

- **Text:** open `index.html` in any text editor (or click the pencil icon on GitHub) and change the words between the tags.
- **Colours:** change the values at the top of `styles.css` (`--navy`, `--teal` and so on).
- **Logo:** replace the files in `assets/`, keeping the same file names.

© Meridian Systems. All rights reserved.
