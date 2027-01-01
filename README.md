# FuzeCore official website

The FuzeCore public website is a dependency-free static site. The repository
contains:

- `index.html` - landing page
- `privacy.html` - privacy policy
- `terms.html` - terms of service

There is no build step, package manifest, or application server.

## Local preview

From the repository root, start a local HTTP server:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/`. The policy pages are available at
`/privacy.html` and `/terms.html`.

Stop the server with `Ctrl+C`.

## Deployment

Publish the repository root to a static web host. The server must serve
`index.html`, `privacy.html`, and `terms.html` at the repository-relative URLs
shown above.
