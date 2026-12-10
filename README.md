# Phasedoma

A simple static website: plain HTML, CSS and JavaScript, with no build step.

## Files

```
index.html     the page
css/style.css  styles
js/main.js     footer year and the mobile menu
```

## Run it locally

Open `index.html` in a browser, or start a small local server:

```sh
python3 -m http.server 8000
```

Then go to http://localhost:8000.

## Publish with GitHub Pages

1. Push this folder to a GitHub repository.
2. In the repository, go to **Settings → Pages**.
3. Under **Source**, choose **Deploy from a branch**, pick `main` and `/ (root)`, and save.
4. The site goes live at `https://<username>.github.io/<repository>/` within a minute or two.

To use your own domain, add a file named `CNAME` containing the domain (for example `phasedoma.in`) and point your DNS at GitHub Pages.
