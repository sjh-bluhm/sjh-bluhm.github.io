# My Interests

A personal portfolio website showcasing albums, books, and interesting links.

## Quick Start

1. Enable GitHub Pages in your repository settings (Settings → Pages → Source: main branch)
2. Your site will be live at `https://yourusername.github.io`

## How to Add Content

### Adding Albums

1. Upload your album art image to the `images/albums/` folder
2. Open `albums.html`
3. Copy and paste this template inside the `<div class="gallery-grid">` section:

```html
<div class="gallery-item">
  <img src="images/albums/your-album-art.jpg" alt="Album Name">
  <div class="overlay">
    <div class="title">Album Name</div>
    <div class="subtitle">Artist Name</div>
  </div>
</div>
```

4. Update the image path, album name, and artist name
5. Commit and push your changes

### Adding Books

1. Upload your book cover image to the `images/books/` folder
2. Open `books.html`
3. Copy and paste this template inside the `<div class="gallery-grid">` section:

```html
<div class="gallery-item">
  <img src="images/books/your-book-cover.jpg" alt="Book Title">
  <div class="overlay">
    <div class="title">Book Title</div>
    <div class="subtitle">Author Name</div>
  </div>
</div>
```

4. Update the image path, book title, and author name
5. Commit and push your changes

### Adding Links

1. Open `links.html`
2. Copy and paste this template inside the `<ul class="links-list">` section:

```html
<li class="link-item">
  <a href="https://example.com" target="_blank" rel="noopener">
    Link Title Goes Here
  </a>
  <p class="description">
    A brief description of why this link is interesting.
  </p>
  <span class="category">Category</span>
</li>
```

3. Update the URL, title, description, and category
4. Commit and push your changes

## How to Customize Colors and Fonts

### Site-Wide Changes

Edit `css/style.css` and modify the variables at the top:

```css
:root {
  /* Colors */
  --color-bg: #0a0a0a;           /* Background color */
  --color-text: #e8e8e8;         /* Main text color */
  --color-accent: #c9a962;       /* Accent/highlight color */

  /* Fonts */
  --font-heading: 'Playfair Display', Georgia, serif;
  --font-body: 'Inter', sans-serif;
}
```

### Page-Specific Changes

Each page has a `<style>` section in the `<head>` where you can override colors for just that page. For example, to give the albums page a different accent color:

1. Open `albums.html`
2. Find the `<style>` section near the top
3. Uncomment the `:root` block and change the colors:

```css
:root {
  --color-accent: #e07b53;  /* Orange accent for albums page */
}
```

## Changing Fonts

1. Visit [Google Fonts](https://fonts.google.com) and pick new fonts
2. In `css/style.css`, update the `@import` URL with your new fonts
3. Update the `--font-heading` and `--font-body` variables

## File Structure

```
├── index.html          # Landing page
├── albums.html         # Albums gallery
├── books.html          # Books gallery
├── links.html          # Links collection
├── css/
│   └── style.css       # Main stylesheet (customize here)
├── images/
│   ├── albums/         # Upload album art here
│   └── books/          # Upload book covers here
└── README.md           # This file
```
