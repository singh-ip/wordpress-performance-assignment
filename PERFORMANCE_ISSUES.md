# Performance Issues Introduced

## Summary
Intentionally created 4 major performance problems to simulate a poorly optimized WordPress site.

---

## Problem 1: Large Unoptimized Images

### What I Did:
- The images added originally for hero and gallery were large, unoptimized versions. So, I did not optimize them.

## Problem 2: Render-Blocking CSS/JS Resources

### What I Did:
Added multiple external stylesheets and scripts in `functions.php`:
- 4 Google Font families (heavy font files)
- Font Awesome (entire icon library)
- Bootstrap CSS (large framework)
- Animate.css (animation library)
- jQuery UI (large JavaScript library)
- Bootstrap JS (heavy framework)
- Slick Slider, Anime.js, Chart.js (more heavy libraries)

---

## Problem 3: Heavy DOM Structure & Inefficient Query

### What I Did:
Created custom widget that:
- Runs `get_posts()` with `numberposts => -1` (loads ALL posts)
- No pagination, no limits
- Loops through every post and displays full content
- Creates nested HTML for each post (10+ posts = 100+ DOM elements)

---

## Problem 4: Global Script Loading

### What I Did:
Loaded heavy libraries on EVERY page:
- Swiper slider (even pages without sliders)
- Plyr video player (even pages without videos)
- Leaflet maps (even pages without maps)

---

### Lighthouse Warnings Expected:
- ⚠️ Properly size images
- ⚠️ Eliminate render-blocking resources
- ⚠️ Reduce unused JavaScript
- ⚠️ Reduce unused CSS
- ⚠️ Largest Contentful Paint
- ⚠️ Total Blocking Time
- ⚠️ Serve images in next-gen formats

---

## Screenshots
- `reports/broken-lighthouse-report.pdf` - Lighthouse report showing bad scores
- `screenshots/heavy_css_js.png` - Screenshot of heavy CSS/JS resources
- `screenshots/slow_php_function_script_everywhere.png` - Screenshot of heavy post widget and scripts globally