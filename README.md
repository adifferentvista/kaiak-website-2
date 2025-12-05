# KAIAK Website v2

AI Systems for Overwhelmed Leaders - Personal brand and consulting website.

## Tech Stack

- **Framework:** Next.js 14
- **Styling:** Tailwind CSS
- **Fonts:** Instrument Serif (headers) + Inter (body)
- **Hosting:** Vercel

## Quick Start

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build
```

## Project Structure

```
kaiak-site-v2/
├── components/
│   ├── Navigation.jsx
│   ├── Hero.jsx
│   ├── Problem.jsx
│   ├── About.jsx
│   ├── Services.jsx
│   ├── Products.jsx
│   ├── SocialProof.jsx
│   ├── Newsletter.jsx
│   ├── Contact.jsx
│   ├── Footer.jsx
│   └── index.js
├── pages/
│   ├── _app.jsx
│   └── index.jsx
├── styles/
│   └── globals.css
├── tailwind.config.js
├── postcss.config.js
└── package.json
```

## Customization Checklist

Before deploying, update these items:

### Contact Information
- [ ] `components/Contact.jsx` - Update Calendly link
- [ ] `components/Contact.jsx` - Update email address
- [ ] `components/Footer.jsx` - Update LinkedIn URL

### Product Links
- [ ] `components/Products.jsx` - Add Gumroad/LemonSqueezy link for guide

### SEO & Meta
- [ ] `pages/index.jsx` - Update OG image URL
- [ ] Add favicon to `/public/favicon.ico`
- [ ] Add OG image to `/public/og-image.jpg`

### Newsletter Integration
- [ ] `components/Newsletter.jsx` - Integrate with ConvertKit API

### Optional Additions
- [ ] Add professional headshot to About section
- [ ] Add testimonials to SocialProof section
- [ ] Create `/blog` page for content marketing

## Deployment to Vercel

1. Push to GitHub
2. Import project in Vercel
3. Deploy (auto-detects Next.js)

Or use Vercel CLI:
```bash
npm i -g vercel
vercel
```

## Color Palette

- **Navy 900:** #102a43 (primary dark)
- **Navy 800:** #243b53 (buttons, headers)
- **Slate 600:** #475569 (body text)
- **Amber 500:** #f59e0b (accents)
- **Cream:** #fdfbf7 (background)

## Typography

- **Headers:** Instrument Serif
- **Body:** Inter
- **Sizes:** Title 56px, H1 36px, H2 28px, Body 16px
