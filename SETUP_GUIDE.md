# MAISON OVAL - Setup & Deployment Guide

## Overview

This is a modern, light-toned e-commerce website with dark mode support and Pinterest domain verification. Perfect for selling lifestyle essentials with a beautiful, minimalist design.

## Features

✨ **Light & Dark Mode**
- Elegant light theme with warm neutral tones
- Sophisticated dark theme for night browsing
- User preference saved in localStorage
- Smooth CSS transitions

🛍️ **E-Commerce Ready**
- Clean product grid layout
- Category filtering system
- Product badges (New, Premium, Digital)
- Responsive design for all devices

🎨 **Modern Design**
- Minimalist aesthetic with subtle animations
- Warm accent colors (#a38a75)
- Custom scrollbar styling
- Glassmorphism navigation bar

📌 **Pinterest Integration**
- Domain verification meta tag included
- Pinterest Shop-ready structure
- Social-friendly product display

## Quick Start

### 1. Local Development

Simply open `index.html` in your browser. No build process needed!

```bash
# Open the file
open index.html
```

### 2. Deploy to GitHub Pages

The site automatically deploys when you push to `main` or `ecommerce-website` branch.

**Steps:**
1. Go to repository Settings → Pages
2. Select "Deploy from a branch"
3. Choose branch: `ecommerce-website`
4. Root folder: `/`
5. Click Save

Your site will be available at: `https://uppisam.github.io/Everything-at-one-place/`

### 3. Custom Domain Setup

To use a custom domain with Pinterest:

1. **In GitHub:**
   - Settings → Pages → Custom Domain
   - Enter your domain (e.g., `yourdomain.com`)
   - GitHub will create a `CNAME` file

2. **Update DNS Provider:**
   - Point your domain to GitHub Pages IP: `185.199.108.153`
   - Or use: `github.com` with CNAME record

3. **Pinterest Verification:**
   - Domain verification meta tag already in `index.html`
   - Tag value: `6024e85e72131f371204752a3bd185ff`
   - Visit Pinterest to claim your domain

## Customization

### Add Your Products

Edit the product cards in `index.html`:

```html
<div class="product-card">
    <div class="product-image-container">
        <span class="badge">Your Badge</span>
        <img src="your-image.jpg" alt="Product Name">
    </div>
    <div class="product-details">
        <span class="product-category">Category</span>
        <h3 class="product-title">Product Name</h3>
        <div class="product-price">$XX.XX</div>
    </div>
</div>
```

### Change Colors

Modify CSS variables in `:root`:

```css
:root {
    --bg-main: #fcfbfa;           /* Light background */
    --text-main: #1c1b1a;         /* Light text */
    --accent: #a38a75;            /* Warm accent */
}

[data-theme="dark"] {
    --bg-main: #121211;           /* Dark background */
    --text-main: #f5f3f0;         /* Dark text */
    --accent: #d1bfa7;            /* Light accent */
}
```

### Update Brand Name

Replace "MAISON OVAL" with your brand name:
- In `<header>` logo
- In copyright footer

### Add Store Links

Update navigation links in `<nav>`:

```html
<li><a href="https://your-shop.com">Shop All</a></li>
```

## Image Assets

Replace placeholder images:

1. Remove `.image-placeholder` divs
2. Add `<img>` tags with your product images:

```html
<div class="product-image-container">
    <img src="product.jpg" alt="Product Name" style="width: 100%; height: 100%; object-fit: cover;">
</div>
```

## Pinterest Setup

1. **Claim Domain:**
   - Go to Pinterest Business Account
   - Settings → Verification
   - Add custom domain
   - Verify using the meta tag (already included)

2. **Add Products to Catalog:**
   - Create Pinterest Shop
   - Upload products
   - Link back to your website

3. **Rich Pins:**
   - Add schema.json for product rich pins
   - Include structured data for better visibility

## Performance Tips

- Optimize product images (compress, use WebP)
- Use CDN for faster image delivery
- Add lazy loading for images
- Minimize CSS/JS for faster load times

## Next Steps

1. **Add Product Images:** Replace placeholders with real product photos
2. **Set Up Payment:** Integrate Shopify, WooCommerce, or Stripe
3. **Analytics:** Add Google Analytics or Mixpanel
4. **SEO:** Add meta descriptions and open graph tags
5. **SSL Certificate:** GitHub Pages provides free HTTPS

## Troubleshooting

**Dark mode not persisting?**
- Check browser localStorage is enabled
- Clear browser cache and try again

**Images not showing?**
- Verify image paths are correct
- Check file extensions (.jpg, .png, .webp)
- Use absolute URLs for external images

**Domain not verified on Pinterest?**
- Wait 24-48 hours for DNS propagation
- Verify meta tag is in `<head>` section
- Check Pinterest domain settings

## Support

For issues or questions:
1. Check GitHub Issues
2. Review HTML/CSS comments
3. Test in different browsers

---

**Built with ❤️ for elegant e-commerce**
