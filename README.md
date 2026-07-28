# parthmule.com

A dependency-free static landing page for [parthmule.com](https://parthmule.com).

## Preview locally

From the repository root:

```sh
python3 -m http.server 8000 --directory public
```

Then open <http://localhost:8000>.

## Deploy to Cloudflare Pages

Connect this repository to Cloudflare Pages and use:

- Framework preset: `None`
- Build command: leave blank
- Build output directory: `public`

No environment variables or package installation are required.
