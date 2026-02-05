# Family Business Network Website

A modern, professional Hugo website showcasing a family business network operating across Albania, Greece, London, and Germany.

## Features

- 🗺️ **Interactive Map**: Click on locations to view businesses in each country
- 📱 **Responsive Design**: Looks great on all devices
- ⚡ **Fast & Lightweight**: Built with Hugo for optimal performance
- 🎨 **Professional Styling**: Using Tailwind CSS and custom typography
- 🏢 **6 Business Pages**: Detailed pages for each family business
- 🌍 **Multi-Country**: Covers operations in 4 European countries

## Business Portfolio

### Albania 🇦🇱
- **TV Broadcast**: Television broadcasting network
- **Travel Agency**: Premium travel experiences

### Greece 🇬🇷
- **Construction & Renovation**: Building and renovation services

### United Kingdom 🇬🇧
- **Construction & Renovation**: Premium London construction
- **Heating Solutions**: Residential and industrial heating

### Germany 🇩🇪
- **Software Development**: Modern software solutions

## Installation

### Prerequisites
- [Hugo Extended](https://gohugo.io/installation/) (v0.112.0 or later)

### Quick Start

1. **Navigate to the project directory**:
   ```bash
   cd family-business-site
   ```

2. **Run the development server**:
   ```bash
   hugo server -D
   ```

3. **Open your browser** and visit:
   ```
   http://localhost:1313
   ```

## Building for Production

To build the static site for deployment:

```bash
hugo
```

The built site will be in the `public/` directory.

## Project Structure

```
family-business-site/
├── content/
│   ├── businesses/          # Individual business pages
│   │   ├── tv-broadcast-albania.md
│   │   ├── travel-agency-albania.md
│   │   ├── software-germany.md
│   │   ├── construction-greece.md
│   │   ├── construction-london.md
│   │   └── heating-london.md
│   └── contact.md
├── themes/
│   └── corporate/
│       ├── layouts/
│       │   ├── _default/
│       │   │   ├── baseof.html    # Base template
│       │   │   ├── single.html    # Business page template
│       │   │   └── contact.html   # Contact page
│       │   ├── partials/
│       │   │   ├── header.html
│       │   │   └── footer.html
│       │   ├── index.html         # Homepage with map
│       │   └── section/
│       │       └── businesses.html # All businesses listing
│       └── static/
│           ├── css/
│           └── js/
│               └── main.js        # Interactive map logic
└── hugo.toml                      # Site configuration
```

## Customization

### Updating Business Information

Edit the markdown files in `content/businesses/` to update:
- Business names and descriptions
- Services offered
- Contact information
- Features and benefits

Each business page uses front matter for key information:

```yaml
---
title: "Your Business Name"
location: "City, Country"
location_flag: "🇬🇧"
industry: "Your Industry"
tagline: "Your tagline"
contact_email: "email@example.com"
phone: "+44 20 1234 5678"
---
```

### Changing Colors

Edit the CSS variables in `themes/corporate/layouts/_default/baseof.html`:

```css
:root {
    --color-primary: #1a365d;     /* Main blue */
    --color-secondary: #2c5282;   /* Secondary blue */
    --color-accent: #d4af37;      /* Gold accent */
    --color-light: #f7fafc;       /* Light background */
    --color-text: #2d3748;        /* Text color */
}
```

### Adding New Businesses

1. Create a new markdown file in `content/businesses/`
2. Copy the front matter from an existing business page
3. Update the information
4. Add a marker to the map in `themes/corporate/layouts/index.html`

### Modifying the Map

The interactive map is in `themes/corporate/layouts/index.html`. To add or modify locations:

1. Add a new `<g class="location-marker">` element in the SVG
2. Create corresponding business cards with matching `data-location` attributes
3. Update the JavaScript in `main.js` if needed

## Technologies Used

- **Hugo**: Static site generator
- **Tailwind CSS**: Utility-first CSS framework (via CDN)
- **Google Fonts**: Crimson Pro (serif) and DM Sans (sans-serif)
- **Vanilla JavaScript**: For interactive features
- **SVG**: For the interactive map

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Deployment

This Hugo site can be deployed to:
- **Netlify**: Drag and drop the `public/` folder or connect your git repo
- **Vercel**: Import the project and Vercel will auto-detect Hugo
- **GitHub Pages**: Use GitHub Actions to build and deploy
- **Any static host**: Upload the contents of `public/` folder

### Example Netlify Deployment

1. Build the site: `hugo`
2. Deploy the `public/` directory to Netlify
3. Set build command to `hugo` and publish directory to `public`

## License

This is a custom website template for family business use.

## Support

For questions or issues, please contact the development team.

---

Built with ❤️ for the Family Business Network
