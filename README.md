# Kizuna 絆

A concept website for a real estate service that helps international students, expats and investors find and manage homes in Japan. *Kizuna* means a lasting bond.

**[See it live](https://kizuna.postiusgroup.com/)**

![Kizuna home page](docs/screenshots/home.png)

**Status:** design and front-end concept. Testimonials, partner names and contact details on the site are sample content.

## What it shows

- A complete single-page marketing site: services, renovation, investment and contact sections.
- A contact form validated in the browser that opens the visitor's email client, so no personal data is collected or stored.
- Fully static, type-checked and deployed by GitHub Actions on every push.

## Deployment

This is a **client-only static site** (no backend) deployed to GitHub Pages
behind a custom domain. The contact form opens the visitor's email client via
a `mailto:` link.

### Automatic Deployment

1. Push to the `main` branch
2. `.github/workflows/static.yml` type-checks, builds the client, and deploys it
3. The site is served at **https://kizuna.postiusgroup.com/**

### Custom domain setup

The domain is configured via the committed `client/public/CNAME` file
(`kizuna.postiusgroup.com`). To point it at GitHub Pages:

1. In your DNS provider (Cloudflare), add a `CNAME` record:
   `kizuna` → `nilpost.github.io`
2. In repository **Settings → Pages**, set the source to **"GitHub Actions"**
   and the custom domain to `kizuna.postiusgroup.com` (enable "Enforce HTTPS")

To serve from a plain `github.io` project path instead, set `base` in
`vite.config.ts` to `"/<repository-name>/"` and remove the `CNAME` file.

## Development

### Local Development

```bash
# Install dependencies
npm install

# Start development server
npm run dev
```

### Build for Production

```bash
# Build the static site (outputs dist/public/index.html)
npm run build
```

## Project Structure

```
├── client/                 # Frontend React application (SPA)
│   ├── public/            # Static assets copied verbatim (incl. CNAME)
│   ├── src/
│   │   ├── components/    # React components
│   │   ├── pages/         # Page components
│   │   └── lib/           # Utilities
│   └── index.html         # HTML entry point
├── .github/workflows/     # GitHub Actions (build + deploy to Pages)
└── vite.config.ts         # Vite config
```

## Technologies

- **Frontend**: React 18, TypeScript, Vite
- **Styling**: Tailwind CSS, Shadcn/ui
- **Forms**: React Hook Form, Zod validation
- **Icons**: Lucide React
- **Deployment**: GitHub Pages, GitHub Actions

## Licence

MIT, as declared in `package.json`.
