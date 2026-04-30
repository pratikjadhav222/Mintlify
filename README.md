# Mintlify Documentation Website – Recreation

A desktop-first HTML/CSS recreation of the [Mintlify](https://mintlify.com) documentation platform website.

## Sections Recreated

1. **Top Navigation Bar** – Logo, nav links (Customers, Pricing, Enterprise, Blog, Docs, Changelog), Log in + Get started CTA
2. **Hero Section** – Headline, subtext, email input + CTA button, background grid illustration, doc preview mockup
3. **Trusted By / Logos** – Row of company logos (Anthropic, Resend, Supabase, Loops, Trigger.dev, Neon, Raycast, Fey)
4. **Documentation Preview Section** – Full sidebar navigation, main content area, table of contents, code blocks, callouts
5. **Feature Highlights** – Two-column sections: MDX/code editor visual + Analytics dashboard visual
6. **Intelligent Assistant / UI Preview** – AI chat mockup with description and feature list
7. **Enterprise Features Section** – 6-card grid covering SSO, SOC 2, Custom Domains, RBAC, Audit Logs, SLA
8. **Case Studies / Customer Stories** – 3-card layout with company stories and metrics
9. **Final Call-To-Action** – Large heading, description, primary + secondary CTA buttons
10. **Footer** – 5-column layout with brand info, Product, Resources, Company, Legal links

## Fonts Used

- **Inter** (Google Fonts) – weights 300, 400, 500, 600, 700

## Colors Used

| Token | Value | Usage |
|-------|-------|-------|
| Background | `#0a0a0a` | Page background |
| Surface | `#111111` | Cards, nav |
| Surface 2 | `#181818` | Elevated elements |
| Border | `#222222` | Dividers |
| Text Primary | `#ffffff` | Headings |
| Text Secondary | `#a1a1aa` | Body text |
| Text Muted | `#71717a` | Captions, labels |
| Brand Green | `#00e599` | CTAs, accents, highlights |
| Brand Green Dark | `#00b377` | Hover states |

## Constraints Met

- ✅ HTML and CSS only
- ✅ No JavaScript
- ✅ No TailwindCSS
- ✅ No animations
- ✅ Desktop-only layout (min-width: 1200px)

## How to Run

Just open `index.html` in any browser. No build step required.

```bash
open index.html
# or
npx serve .
```

## Hosting

Can be hosted on GitHub Pages, Netlify, or any static host by pointing to `index.html`.
