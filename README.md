# Animated Image Gallery

A small gallery experiment combining a custom image interaction with GSAP motion and Lenis scrolling.

## Code map

- [index.html](<index.html>)
- [script.js](<script.js>)

## Run locally

~~~sh
git clone https://github.com/Anant23452/Gallary.git
cd Gallary
python -m http.server 8000
~~~

Open http://localhost:8000. Any static HTTP server is suitable; no npm build is required. If the page loads fonts, images, or libraries from a CDN, those resources need network access.

## Scope and credits

The page uses CDN-loaded styling and animation libraries. It does not provide image upload, accounts, or a gallery database.

## Next improvement

Test the image interaction on touch devices and provide a usable reduced-motion path.

No automated browser or accessibility test suite is included. Check the actual page before making performance or accessibility claims.
