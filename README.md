# eva01usbconfig

Configuration editor for the EVA01 lightsaber over USB (Web Serial).

Single self-contained page (`public/index.html`), no build and no dependencies.
Open it in Chrome or Edge (Web Serial): locally, or from the Cloudflare deploy.

## Cloudflare

`wrangler.jsonc` serves the `public/` folder as static assets, so the repository
can be imported as is in Workers & Pages (or deployed with `npx wrangler deploy`).

Part of the EVA01 lightsaber project.
