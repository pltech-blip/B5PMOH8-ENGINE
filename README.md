# B5PMOH8 ENGINE

A responsive, premium fantasy-inspired community landing page for the B5PMOH8 ENGINE MMORPG community.

## Design

- Dark navy interface with metallic-gold accents.
- Responsive navigation and mobile menu.
- Hero, community shortcuts, game discovery, community forums, events, downloads, showcase and footer sections.
- Plain HTML, CSS and JavaScript; no build step or package installation required.

## Run locally

Open `index.html` in a browser, or serve this directory with any static web server.

## Deployment

The site can be deployed to any static hosting provider, including GitHub Pages or a web host serving `index.html`.

The intended GitHub Pages address is `https://pltech-blip.github.io/B5PMOH8-ENGINE/`. This is a project-site URL; no custom `.com` domain is required.

## Forum integration

The Forums navigation currently points to the on-page Community Forums section. Update its link in `index.html` to the verified public Flarum URL or path when the existing forum deployment is reachable.

## Assets and external services

The visual background photography is loaded from Unsplash and typography from Google Fonts. A network connection is required for those external assets. Replace them with locally licensed assets if you want a fully self-contained deployment.

## Security and data separation

This repository contains only static website source. Do not commit Flarum's SQLite database, `config.php`, credentials, API tokens, backups, or private user data.