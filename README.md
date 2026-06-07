# HANUMANKIND — Big Dawgs Website

A bold, high-energy single-page artist website inspired by **HANUMANKIND**, **Big Dawgs**, and the South Side aesthetic. The site uses a dark grunge visual language, rust-red highlights, oversized typography, scroll animations, glitch effects, responsive sections, and interactive cards.

## Preview

This project is built as a single HTML file:

```text
hanumankind-final.html
```

Open the file directly in a browser or host it with GitHub Pages, Netlify, Vercel, or any static hosting service.

## Features

- Full-screen cinematic hero section
- Animated preloader with loading percentage
- Sticky navigation with desktop links and mobile menu
- Custom desktop cursor with hover state
- Scroll progress bar
- GSAP-powered reveal animations
- ScrollTrigger-based stats counter
- Glitch title effect
- Infinite marquee banner
- 3D tilt album/music cards
- Artist story section
- Video/visuals section
- Tour dates section
- Merchandise/shop section
- Newsletter subscription form
- Responsive layout for mobile, tablet, and desktop
- Reduced-motion support for accessibility

## Tech Stack

This is a pure front-end static website.

- **HTML5** — page structure
- **CSS3** — styling, layout, responsive design, animations
- **Vanilla JavaScript** — interactions and event handling
- **GSAP** — animation engine
- **GSAP ScrollTrigger** — scroll-based animations
- **Phosphor Icons** — icon system
- **Google Fonts** — typography
- **Unsplash images** — placeholder/background visuals

## External Dependencies

The project uses CDN links inside the HTML file:

```html
<script src="https://unpkg.com/@phosphor-icons/web"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/ScrollTrigger.min.js"></script>
```

Google Fonts used:

- Anton
- Big Shoulders Display
- Koulen
- Permanent Marker
- Space Mono

## Getting Started

### 1. Download or clone the project

```bash
git clone https://github.com/your-username/hanumankind-big-dawgs-site.git
cd hanumankind-big-dawgs-site
```

### 2. Open the site

Since this is a static HTML project, you can open it directly:

```bash
open hanumankind-final.html
```

On Windows, double-click the file or open it in your browser.

### 3. Optional: Run with a local server

Using Python:

```bash
python -m http.server 5500
```

Then visit:

```text
http://localhost:5500/hanumankind-final.html
```

## Project Structure

```text
.
├── hanumankind-final.html
└── README.md
```

The HTML file contains all page markup, styles, and JavaScript in one file.

## Main Sections

| Section | Description |
|---|---|
| Hero | Main landing screen with Big Dawgs title, CTA buttons, and animated background |
| Marquee | Moving text strip with bold music-inspired phrases |
| Stats | Animated counters for streams, views, reach, and rankings |
| Music | Discography-style cards with 3D tilt effects |
| Story | Artist narrative section with visual branding |
| Visuals | Video-inspired section with play-button UI |
| Tour | Tour date cards with venue and ticket states |
| Shop | Merchandise cards for tee, hoodie, and cap |
| Newsletter | Email capture form with alert-based submit behavior |
| Footer | Brand links, contact area, and social icons |

## Customization

### Change colors

Edit the CSS variables inside `:root`:

```css
:root {
  --rust: #a83232;
  --void: #050505;
  --off-white: #e6e6e6;
}
```

### Change fonts

Update the Google Fonts link in the `<head>` and the CSS font variables:

```css
--font-hero: 'Anton', sans-serif;
--font-condensed: 'Big Shoulders Display', sans-serif;
--font-marker: 'Permanent Marker', cursive;
--font-mono: 'Space Mono', monospace;
```

### Change images

Replace the Unsplash image URLs used in the CSS and inline card backgrounds with your own image URLs or local assets.

Example:

```css
background-image: url('your-image.jpg');
```

### Change tour dates

Find the `TOUR` section in the HTML and edit the venue names, cities, dates, and button states.

### Change merch products

Find the `SHOP` section and edit product names, descriptions, prices, badges, and images.

## Deployment

### Deploy on GitHub Pages

1. Create a new GitHub repository.
2. Upload `hanumankind-final.html` and rename it to `index.html`.
3. Upload this `README.md` file.
4. Go to **Settings → Pages**.
5. Under **Source**, choose your main branch.
6. Save and open the generated GitHub Pages URL.

### Deploy on Netlify

1. Rename `hanumankind-final.html` to `index.html`.
2. Drag and drop the project folder into Netlify.
3. Netlify will publish the static site automatically.

## Notes

- The current newsletter form uses a simple browser alert. Connect it to a backend, Formspree, Mailchimp, or Supabase for real email collection.
- The site depends on internet access for CDN scripts, fonts, icons, and external images.
- For production, consider downloading important assets locally to improve reliability and loading speed.
- Replace placeholder links (`#`) with real Spotify, YouTube, Instagram, ticket, and shop links.
- Rename `hanumankind-final.html` to `index.html` before deploying as a homepage.

## License

This project is for educational and portfolio use. If using artist names, music branding, or commercial imagery, make sure you have the required permissions before publishing publicly.

---

Made with HTML, CSS, JavaScript, and GSAP.
