# Arido Software Website

Static landing page representing the company profile, services, partners, information security policy, and contact options for Arido Software.

By fvicente 2022.

---

## Local Development

Since this is a static website, you can run it locally using any static file server. A local server is **required** because the 360° Panorama viewer (Pannellum) loads the panorama image asset via AJAX, which will trigger CORS browser blocks if opened directly via `file://`.

### Run via Node.js (Recommended)

You can serve the directory instantly using `npx`:

```bash
npx serve .
```

Or with `live-server` (automatic reload):

```bash
npx live-server
```

---

## Build & Asset Optimization

The website loads the minified JavaScript file `main-min.js` to optimize performance. When modifying the source files, update the minified versions before committing or deploying.

### Minifying JavaScript

If you make changes to `main.js`, regenerate `main-min.js` using `uglify-js`:

```bash
npx uglify-js main.js -o main-min.js -c -m
```

### Minifying CSS (Optional)

If you need to minify `main.css` to `main-min.css`:

```bash
npx clean-css-cli -o main-min.css main.css
```

---

## Deployment

The website is hosted on **Netlify** and is set up with continuous deployment (CD). Every push to the `master` branch of this repository is built and deployed automatically.
- Live URL: [https://aridosoftware.com/](https://aridosoftware.com/)

---

## Documentation

Detailed information about the architecture and security guidelines is available in the `documentation/` directory:

- [Website Documentation](documentation/documentation.md)
- [Security Requirements](documentation/readme.reqs.md)


## Versions

- v1.0.0 - initial version
