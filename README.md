# fieldnotes.

An M01 responsive homepage concept for **fieldnotes.**, a fictional travel
discovery and personal journaling platform.

The homepage includes the core brand experience, sample destinations, sample
travel stories, and an honest coming-soon profile placeholder. It is a static
frontend only: profiles, saved destinations, and personal journaling are not
implemented.

## Files

- `index.html` — semantic page content and image references
- `css/style.css` — responsive visual system and layouts
- `js/main.js` — accessible mobile navigation behavior

The fonts are declared with the requested Playfair Display and Inter font
families plus system fallbacks. No external font service or package dependency
is used.

Destination and story photography is loaded from stable Unsplash image URLs.
An internet connection is needed to display the photographs; the page has
background-color fallbacks if an image cannot load. Review image licensing and
credits before publishing beyond this concept.

## Open and test locally

1. Open `index.html` directly in a modern browser. No build step or package
   installation is required.
2. Keep an internet connection available to load the remote photographs.
3. Resize the browser to a narrow/mobile width and use the menu button to open
   and close navigation. Try `Tab`, `Enter`, and `Escape` to check keyboard
   behavior.
4. Follow each navigation link and verify the Profile link reaches the
   coming-soon notice.
5. Use the browser developer tools to check the Console for errors and the
   responsive device preview to inspect mobile and tablet layouts.
