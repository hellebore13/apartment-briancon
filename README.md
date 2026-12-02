# Briançon Apartment Rental Website

A Jekyll-based website for an apartment rental in Briançon, French Alps. Built using the Agency Jekyll theme.

## Quick Start - GitHub Pages Deployment

No local setup required! GitHub Pages will automatically build your Jekyll site.

1. **Push to GitHub:**
   ```bash
   git add .
   git commit -m "Initial apartment rental site"
   git push origin main
   ```

2. **Enable GitHub Pages:**
   - Go to your repository on GitHub
   - Click Settings → Pages
   - Under "Source", select "Deploy from a branch"
   - Choose "main" branch and "/ (root)" folder
   - Click Save

3. **Access your site:**
   - The site is live at: `https://www.nidmontagnard-briancon.com/` (custom domain, see `CNAME`)
   - It may take a few minutes for the initial build

### Customization

- **Content**: Edit `_data/sitetext.yml` for main content
- **Gallery**: Update portfolio items in `_portfolio/` folder
- **Images**: Add your apartment photos to `assets/img/portfolio/`
- **Configuration**: Modify `_config.yml` for site settings
- **Contact**: Update email in `_config.yml` for booking inquiries

### Deployment

This site is configured for GitHub Pages deployment:
1. Push to GitHub repository
2. Enable GitHub Pages in repository settings
3. The site is live at `https://www.nidmontagnard-briancon.com/`. The `CNAME` file sets the custom domain, DNS is managed in Cloudflare (DNS only), and `baseurl` in `_config.yml` stays empty.

## Features

- Responsive design
- Image gallery for apartment photos
- Amenities section
- Local attractions timeline
- Contact form for bookings
- Mobile-friendly navigation

## Credits

Based on the [Agency Jekyll Theme](https://github.com/raviriley/agency-jekyll-theme) by Ravi Riley.
