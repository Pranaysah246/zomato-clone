# Zomato Clone

A responsive Zomato-inspired restaurant discovery landing page built with HTML
and Tailwind CSS. This is a front-end demo; the location selector and search
field are visual UI and are not connected to a restaurant service.

## Features

- Hero section with a location selector and restaurant search field
- Responsive layout styled with Tailwind CSS
- Local image assets in the `Images/` directory

## Run locally

Open `index.html` in a browser. Tailwind CSS is loaded from its browser CDN, so
an internet connection is needed for the page styles to load.

## Deploy with GitHub Pages

1. In the repository settings, open **Pages**.
2. Set the build and deployment source to **GitHub Actions**.
3. Push to the `main` branch. The workflow in `.github/workflows/pages.yml`
   publishes the site.

## Project files

- `index.html` — page structure and content
- `Images/` — image assets used by the page
- `.github/workflows/pages.yml` — GitHub Pages deployment workflow
