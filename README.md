# NovelReader — Blogger Theme

A Blogger (Blogspot) theme designed for light novel / web novel reading sites.

## Features

- Dark mode, light mode, and sepia mode support
- Responsive design with mobile-friendly reader
- Sticky top bar with search
- Novel grid cards with cover images
- Chapter reader with adjustable font size/family
- Reading progress bar
- Focus mode for distraction-free reading
- Table of Contents (ToC) drawer
- "Continue Reading" section to resume where you left off
- Prev/Next chapter navigation
- Cookie consent banner (GDPR-compliant)
- Scroll to top button
- Google AdSense integration (auto ads + manual slots)
- SEO optimized (Open Graph, Twitter Cards, Structured Data)

## Setup

1. Go to your Blogger dashboard.
2. Navigate to **Theme** > **Edit HTML**.
3. Replace the entire theme XML with the contents of `theme-v5.5.1.xml`.
4. Update the placeholders:
   - `ca-pub-XXXXXXXXXXXXXXXX` — your Google AdSense publisher ID
   - `YOUR_FACEBOOK` — your Facebook page/profile slug
   - `YOUR_TWITTER` — your Twitter/X username
   - `YourName` — your site/brand name
   - `62XXXXXXXXX` — your WhatsApp number (with country code)
   - `https://www.example.com` — your actual blog URL
5. Save the theme.

## Configuration

The theme settings can be found in the `linkMagzSetting` object inside the XML:

```javascript
linkMagzSetting = {
  menuSticky : false,
  relatedPosts : true,
  jumlahRelatedPosts : "8",
  relatedPostsThumb : true,
  infiniteScrollNav : true,
  tombolDarkmode : true,
  scrollToTop : true,
  fullwidthImage : true,
  // ... and more
};
```

## Ad Slots

The theme supports manual ad slots at these positions:
- `above-title` — above the article title
- `below-article` — below the article content
- `top` — top of the page
- `bottom` — bottom of the page
- `inarticle` — inserted every N paragraphs (configurable)

Leave slot IDs empty to use Google Auto Ads only.

## License

MIT
