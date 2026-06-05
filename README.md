# L&P Designer — Shopify Dawn Theme Customization

> **Theme:** Dawn (free — Shopify OS 2.0)
> **Brand:** L&P Designer — *"Luxury you can actually wear every day"*
> **Location:** 1246 N Tamiami Trl #6, North Fort Myers, FL

## Project Structure

```
lp-shopify-theme/
├── assets/
│   └── lp-brand.css              # Brand custom CSS (Dawn overrides)
├── sections/
│   ├── lp-hero.liquid             # Hero section with overlay & CTAs
│   ├── lp-pillars.liquid          # "The Pillars" 3-column feature strip
│   ├── lp-experience.liquid       # Split image/text "The Experience"
│   ├── lp-collections-preview.liquid # 3-card collection grid
│   └── lp-signature-cta.liquid    # Black bg CTA section
├── templates/
│   └── product.liquid             # Custom product page layout
├── config/
│   └── settings_data.json         # Theme color/typography presets
├── collections-setup.md           # Collection configuration guide
├── lp-homepage-prototype.html     # Standalone HTML prototype
└── README.md                      # This file
```

## How to Use

### 1. Install Dawn Theme
1. In Shopify Admin → Online Store → Themes
2. Add theme → Explore free themes → Select **Dawn**
3. Click "Add to theme library"
4. Click "Customize"

### 2. Apply Brand Custom CSS
1. In Shopify Admin → Online Store → Themes → Actions → Edit code
2. Upload `assets/lp-brand.css` to the Assets folder
3. In `layout/theme.liquid`, add before `</head>`:
   ```liquid
   {{ 'lp-brand.css' | asset_url | stylesheet_tag }}
   ```

### 3. Add Custom Sections
1. Upload each `.liquid` file from `sections/` to Shopify's Sections folder
2. In Theme Editor, add the sections to your homepage in this order:
   - **LP Hero** (1st)
   - **LP Pillars** (2nd)
   - **LP Experience** (3rd)
   - **LP Collections Preview** (4th)
   - **LP Signature CTA** (5th)

### 4. Configure Theme Colors
In Theme Settings → Colors, set:
| Color | Hex |
|-------|-----|
| Primary background | #F5F1EA |
| Secondary background | #FFFFFF |
| Text | #0A0A0A |
| Accent/Buttons | #C6A96B |
| Footer background | #0A0A0A |

### 5. Configure Typography
In Theme Settings → Typography:
| Field | Value |
|-------|-------|
| Heading font | Playfair Display |
| Body font | Inter |
| Button style | Uppercase, 0.05em letter-spacing |

### 6. Create Collections
See `collections-setup.md` for detailed setup:
- New Arrivals
- Best Sellers
- Essentials

### 7. Set Up Navigation
```
Home | Shop All | New Arrivals | Best Sellers | Essentials | Our Story | Visit Us
```

## Brand Guidelines Reference

| Element | Style |
|---------|-------|
| Color palette | Primary Black #0A0A0A, Luxe Cream #F5F1EA, Soft Gold #C6A96B, Muted Gray #8A8A8A |
| Headline font | Playfair Display (elegant serif) |
| Body font | Inter (clean sans-serif) |
| Buttons | Sharp corners (0px radius), Gold fill or thin border |
| Spacing | Large margins, generous padding throughout |
| Animations | Subtle fade-ins (0.6s), slow hover transitions for gold accents |
| Borders | Thin (1px) or non-existent |
| Icons | Fine-lined, minimal, in Soft Gold or Black |

## Quick Links
- [Shopify Dawn Theme Docs](https://shopify.dev/themes)
- [Google Fonts: Playfair Display](https://fonts.google.com/specimen/Playfair+Display)
- [Google Fonts: Inter](https://fonts.google.com/specimen/Inter)
