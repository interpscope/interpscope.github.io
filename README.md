# interpscope.github.io

Source of https://interpscope.com. A push to `main` publishes the site through GitHub Pages.

- `index.html`: the whole page, with its styles, script, logo and font.
- `favicon.*`, `favicon-96.png`, `favicon-192.png`, `apple-touch-icon.png`: the square crystal tab icons. When they change, raise the `?v=` number in `index.html` so browsers load the new ones.
- `CNAME`: the site's domain. Keep it.

Logo colours, top to bottom: pale green `#9aff9a`, lime `#c0ff3e`, yellow `#ffd84a`, orange `#ff8a2a`, red-orange `#ff4500`. Letter: `#0b1204`.

Page colours are set once, in `:root` at the top of the styles. The background is light orange `#ffce99`, a light orange with a touch of red.

The lettering is `interPSCOPE Sans`, drawn to match the logo and embedded in `index.html` in two weights. Sora is the fallback for characters it lacks, such as `&`.
