# Flipside

Portfolio concept storefront for a jigsaw puzzle binder. Static HTML, Tailwind CSS v4 (browser CDN), vanilla JS. Nothing is sold, sent or stored.

Product art is illustrated SVG in `img/`. `index.html` requests `https://flipside-puzzles.netlify.app/img/*.jpg`, which `netlify.toml` rewrites to the SVG files, so images appear once this repo is deployed to that Netlify project.
