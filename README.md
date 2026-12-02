# Tril$oft VST Division

Static marketing site. The homepage is a full-screen scroll film with a desktop layout and a portrait layout (tablet portrait and phones). Each plug-in gets its own page and its own theme. Wild Card is the first one.

No framework and no build step. The live site is static files in S3 behind CloudFront (see Deploy below); `node server.js` is only for local dev and its clean-URL behavior is mirrored by the CDN config.

## Run locally

```bash
node server.js
```

Then open [http://localhost:8080](http://localhost:8080).

`PORT` defaults to `8080`. The process listens on `0.0.0.0`.

| URL | Page |
| --- | --- |
| `/` | Homepage |
| `/wildcard` | Wild Card |
| `/wildcard.html` | Same Wild Card page |
| `/conceal-n-strike` | Conceal-N-Strike |
| `/conceal-n-strike.html` | Same Conceal-N-Strike page |
| `/bruno` | Bruno |
| `/bruno.html` | Same Bruno page |
| `/midi-fart-sniffer` | MIDI Fart Sniffer |
| `/midi-fart-sniffer.html` | Same MIDI Fart Sniffer page |

Paid plug-ins are listed before MIDI Fart Sniffer. The free section stays last.
| `/privacy` | Privacy policy |
| `/support` | Support. Email help@trilsoft.com. |
| `/faq` | FAQ. Refunds live at `/faq#refunds`. Installers live at `/faq#installers`. |
| `/refunds` | Redirects to `/faq#refunds` (`/refunds.html` too) |
| `/llms.txt` | Short site summary for language models |

## Deploy on AWS (S3 + CloudFront)

Live: S3 bucket `trilsoft-vst-site-f19f1525`, CloudFront distribution `ELSCB1CI491YP` ("Trilsoft VST Division static site (preview)", alias `vst.trilsoft.com`). Use the `hermes-admin` AWS profile (`~/.aws/credentials`).

```bash
export AWS_PROFILE=hermes-admin
aws s3 sync public/ s3://trilsoft-vst-site-f19f1525
# Markdown must serve as text/markdown (s3 sync uploads it as octet-stream):
for f in SKILL.md references/*.md; do
  aws s3 cp "s3://trilsoft-vst-site-f19f1525/$f" "s3://trilsoft-vst-site-f19f1525/$f" \
    --content-type "text/markdown; charset=utf-8" \
    --metadata-directive REPLACE \
    --cache-control "public, max-age=0, must-revalidate"
done
aws cloudfront create-invalidation --distribution-id ELSCB1CI491YP --paths "/*"
```

No `--delete` on the sync (additive only). HTML is revalidated (`max-age=0`); images cache for a week; CloudFront handles gzip. The old Railway/Dockerfile path (`railway.toml`, `Dockerfile`) is retired — `server.js` stays for local dev only.

To ship a change, commit to `main`, push, then run the sync + invalidation above.

## Buy Now

Every Buy Now button reads [`public/js/site-config.js`](public/js/site-config.js). Wild Card is a plain link to its live Stripe Payment Link:

```js
window.TRILOSOFT = {
  paymentLinks: {
    wildcard: "https://buy.stripe.com/bJedR8bkvgvX49P4ZabII00",
    "conceal-n-strike": "https://buy.stripe.com/6oU7sKbkv0wZ21H8bmbII01",
    bruno: "https://buy.stripe.com/eVq9ASagr7ZrfSx2R2bII02",
    mac: "https://buy.stripe.com/14A14m3S3frT8q54ZabII03",
  },
  API_BASE_URL: "",
  products: {
    wildcard: "wildcard",
    "conceal-n-strike": "conceal-n-strike",
    bruno: "bruno",
  },
};
```

`server.js` copies `paymentLinks.wildcard` into each Wild Card Buy Now `href`, including the homepage fallback inside `<noscript>`. The button is an ordinary link.

The links in the file are the live Payment Links. `PAYMENT_LINK_WILDCARD`, `PAYMENT_LINK_CONCEAL_N_STRIKE`, and `PAYMENT_LINK_BRUNO` still replace the matching entry when that variable is set (https only), both in `/js/site-config.js` and in the HTML `href`s. One plug-in's link is never copied onto the other. Hyphens in a slug become underscores in the variable name (`conceal-n-strike` → `PAYMENT_LINK_CONCEAL_N_STRIKE`). The S3/CloudFront deploy does not set those variables, so the file values are what ships.

MIDI Fart Sniffer is free. Its page and the homepage section use a Get Free Key form, not Buy Now. The form POSTs JSON `{"product":"fart-sniffer","email":"...","website":""}` to `{licenseBase}/api/free-key`. `licenseBase` in `site-config.js` is `https://vst-license.trilsoft.com`. `website` is a hidden honeypot. The price on the page is the word Free.

Bruno is $20. `paymentLinks.bruno` is his Stripe Payment Link, and the bar on `public/bruno.html` shows `$20`. Set `PAYMENT_LINK_BRUNO` on the service to replace the link in the file. An empty value is what keeps a Buy Now button on the page, so don't clear his entry.

Mac is $20. `paymentLinks.mac` is his Stripe Payment Link. `PAYMENT_LINK_MAC` replaces it the same way.

`API_BASE_URL` is only the fallback for a plug-in with no payment link. Leave it empty and those buttons stay on the page. When it is an `http` or `https` origin (the `API_BASE_URL` environment variable overrides the file), a click POSTs `{API_BASE_URL}/checkout?product=<id>` with JSON `{ "product": "<id>" }` and follows a returned `url` (`checkoutUrl` and `checkout_url` too), or submits a form POST so the API can answer with a redirect. `products` maps the button's `data-product` slug to that id.

## Add a plug-in page

Each plug-in is one HTML file with its own look. Copy the idea of [`public/wildcard.html`](public/wildcard.html), not its purple/lime theme, unless the plug-in really shares it.

1. Add `public/<slug>.html`. Point every home link at `/` (the wordmark, the footer, "all plug-ins").
2. Put images in `public/assets/` and reference them from the root, such as `/assets/my-ui.jpg`. Root paths keep working at both `/<slug>` and `/<slug>.html`.
3. Link to the page from the homepage with `/<slug>`.
4. Add Buy Now only where you want it:

   ```html
   <a href="#" data-stripe data-product="my-plugin">Buy Now</a>
   ```

5. Load the shared scripts at the end of `<body>`:

   ```html
   <script src="/js/site-config.js"></script>
   <script src="/js/checkout.js"></script>
   ```

6. Register the slug in `public/js/site-config.js`. A payment link makes Buy Now a plain link. Use `""` until a link exists so the slug stays overridable by `PAYMENT_LINK_<SLUG>` and does not reuse another plug-in's URL.

   ```js
   paymentLinks: {
     wildcard: "https://buy.stripe.com/bJedR8bkvgvX49P4ZabII00",
     "conceal-n-strike": "https://buy.stripe.com/6oU7sKbkv0wZ21H8bmbII01",
   },
   products: {
     wildcard: "wildcard",
     "my-plugin": "my-plugin",
   },
   ```

You do not need to edit `server.js`. `/<slug>` and `/<slug>/` are served from `public/<slug>.html` whenever that file is there, and `/<slug>.html` keeps working. A missing path returns `public/404.html` with status 404.

## Keeping the agent files in sync

`public/SKILL.md` and `public/references/*.md` mirror the product pages. **Every site change that touches a plug-in's price, formats, installer links, activation flow, controls, or support/policy copy must update the matching skill files in the same commit** (new plug-in → new `references/<slug>.md` + SKILL.md catalog entry + `llms.txt` line). If the page and the skill disagree, the page wins — fix the skill.

## Layout

```
public/
  index.html            homepage
  wildcard.html         Wild Card
  conceal-n-strike.html Conceal-N-Strike
  bruno.html            Bruno
  midi-fart-sniffer.html MIDI Fart Sniffer
  privacy.html          privacy policy
  faq.html              FAQ, including the refund policy
  refunds.html          redirect stub for /faq#refunds
  llms.txt              llmstxt.org summary
  SKILL.md              agent support skill (served at /SKILL.md)
  references/           per-plug-in operating docs for the skill
                        (wildcard, conceal-n-strike, bruno, mac, midi-fart-sniffer)
  tour.css              scroll tutorial styles
  tour.js               scroll tutorial engine
  mfs-window.css        MIDI Fart Sniffer's window, rebuilt from the plug-in (with js/mfs-window.js);
                        the tour page and the homepage teaser both draw it
  js/bruno-window.js    Bruno's window, redrawn on a canvas from the plug-in's egui code, with the
                        mood pad's real dots; assets/fonts/bruno holds his three typefaces (OFL)
  404.html
  footer.css            shared footer, same markup on every page
  favicon.svg
  assets/               images, root-addressed
  js/site-config.js     the only purchase config
  js/checkout.js
server.js               static server; Railway start command
teasers/bruno           Remotion source for Bruno's homepage teaser, the same way
teasers/midi-fart-sniffer  Remotion source for the homepage teaser: `npm run render`
                        (syncs the window from public/, renders, re-encodes with a 6-frame GOP)
tools/make-mfs-steel.py the plug-in's galvanized steel as mfs-can.webp and mfs-steel.webp
Dockerfile
railway.toml
```
