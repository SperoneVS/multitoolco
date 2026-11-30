Multi Tool CO website (v2), hosted on GitHub Pages
Live address: https://speronevs.github.io/multitoolco/
Repository:   https://github.com/SperoneVS/multitoolco

Put every file in this folder at the root of the repository (or of the branch/folder GitHub Pages publishes):
  index.html            the whole app (all tools and games, self-contained)
  manifest.webmanifest  lets phones and Chrome/Edge install it as an app
  sw.js                 offline support after the first visit
  icon-192.png, icon-512.png  app icons
  .nojekyll             tells GitHub Pages to serve the files as they are
All paths are relative, so the site works under the /multitoolco/ subpath.
File Share links always point to https://speronevs.github.io/multitoolco/ (the
MTCO_PUBLIC_URL constant at the top of the script in index.html) when the page
is opened from a local file or localhost. File Share needs https and internet.
