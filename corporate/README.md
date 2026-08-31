# FolkTech AI Corporate Website

Production-ready corporate website for FolkTech AI.

## Overview

This is the company website for folktechai.com. It presents FolkTech as an organization that builds local-only AI systems.

The product site (meetserena.ai) is separate and not included in this repository.

## Structure

```
corporate/
├── index.html          # Homepage - company focus
├── products.html       # Product roster
├── about.html          # Company background
├── contact.html        # Contact information
├── privacy.html        # Privacy policy
├── terms.html          # Terms of service
├── 404.html            # Not found page
├── netlify.toml        # Netlify configuration
└── assets/
    ├── css/
    │   └── main.css    # Global styles
    └── images/
        └── favicon.svg # Site icon
```

## Design Principles

- **Institutional register**: Spacious, editorial, restrained
- **Monochrome palette**: Pure white canvas, solid black text
- **Typography**: Medium weight (500), negative tracking on headings
- **Minimal chrome**: Hairline borders, subtle radius
- **No marketing fluff**: Company-first, not SaaS landing page

Inspiration: OpenAI, Anthropic, NVIDIA corporate sites.

## Deployment

This site is configured for Netlify static hosting:

```bash
# Preview locally
python3 -m http.server 8000

# Deploy to Netlify
# Push to repository - Netlify will auto-deploy from /corporate directory
```

## Content Guidelines

### Required Terminology
- Always: "local-only" (not "local-first")
- Product descriptions must match approved copy
- No invented statistics or customer counts
- No per-seat pricing language

### Products
1. **Serena Business** - Organizations, consultative, not per-seat
2. **Serena** - Free Mac app, no account, local-only
3. **Jake** - Home first-response (coming soon)
4. **FTAI** - Developer inference engine

### Contact Information
- Email: michael.folk@folktechai.com, feedback@folktechai.com
- Phone: (725) 296-0471
- Address: 3520 Full Sail Dr, Las Vegas, NV 89115

## Legal

&copy; 2026 FolkTech AI LLC. All rights reserved.
