[![TobyMaxham Static HTML][tobymaxham-static-html-image]][tobymaxham-static-html-edit-link]

A minimal static HTML page to verify that your web server (nginx, Apache, etc.) is serving the correct branch and pointing to the correct webroot.

No PHP, no JavaScript, no build step.


## The problem this solves

When deploying multiple branches or environments it's easy to lose track of
which branch is actually live, or whether nginx is pointing to the right
directory. This repo gives you a dedicated test file per webroot — open it in
the browser and you know immediately.


## Structure

```
./
├── index.html          ← error page (you should never see this)
├── public/
│   └── index.html      ← for projects with a public/ webroot
├── build/
│   └── index.html      ← for projects with a build/ webroot
└── dist/
    └── index.html      ← for projects with a dist/ webroot
```

The root `index.html` shows an error — if you see it, your web server is
pointing to the repo root instead of a subdirectory.


## Usage

Each branch contains its own version of the files with the branch name already
set. Just point your nginx/Apache webroot to the correct subdirectory and open
the page — you'll immediately see which branch is deployed.

```
nginx webroot → /var/www/myproject/public
browser      → shows branch "main" (or "development", "test", ...)
```

If you add a new branch, update the branch name in all three `index.html` files:

```html
<!-- EDIT: branch name -->
<div class="card-val highlight">development</div>
```


## License

MIT — see [LICENSE](LICENSE)

[tobymaxham-static-html-image]: https://socialify.git.ci/TobyMaxham/static-html/image?custom_description=A+minimal+static+HTML+page+to+verify+that+your+web+server+is+serving+the+correct+branch+and+pointing+to+the+correct+webroot.&description=1&font=Raleway&forks=1&language=1&owner=1&pattern=Charlie+Brown&stargazers=1&theme=Light 
[tobymaxham-static-html-edit-link]: https://socialify.git.ci/TobyMaxham/static-html?custom_description=A+minimal+static+HTML+page+to+verify+that+your+web+server+is+serving+the+correct+branch+and+pointing+to+the+correct+webroot.&description=1&font=Raleway&forks=1&language=1&owner=1&pattern=Charlie+Brown&stargazers=1&theme=Light
