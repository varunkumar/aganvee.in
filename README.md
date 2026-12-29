# aganvee.in (2020 site)

A frozen build of the 2020 Gatsby site, served by Cloudflare Workers static assets at https://2020.aganvee.in.
The files are in `site/`. The Gatsby source is in the Git history.

## Branches and tag

- `2020`: the branch for the 2020 site.
- `2020-archive`: a tag that marks the archived site. To see that code, run `git switch --detach 2020-archive`.
- `main`: for the new website.

## Before you push the new website to `main`

In the Cloudflare dashboard, open the `aganvee-2020` Worker. Go to **Settings**, **Build**, **Branch control**. Set the production branch to `2020`. If you do not do this, a push to `main` replaces the 2020 site.

## When the new website takes `aganvee.in`

`aganvee.in` and `www.aganvee.in` now redirect to `2020.aganvee.in`. The `me-redirects` repo does this.

1. In `me-redirects/wrangler.jsonc`, remove the two routes `aganvee.in` and `www.aganvee.in`.
2. In `me-redirects/src/index.js`, remove the two `aganvee.in` entries from `TARGETS`.
3. Push `me-redirects`. Make sure that Cloudflare no longer lists the two domains on the `me-redirects` Worker.
4. Add the two domains to the new website as custom domains.
5. Keep a service worker cleanup at `/sw.js`, or give the new service worker that file name. If you do not, old visitors can stay on a cached copy.

## Deploy

A push to the production branch deploys the site. To deploy by hand, run `npx wrangler deploy`.
