# simontaranto.com

Simon Taranto’s personal homepage. Cloudflare Workers Static Assets serves plain HTML, CSS, and an SVG favicon from `public/`. The homepage has no runtime Worker script, package dependencies, analytics, or build step.

## Local development

Run `npx --yes wrangler@4.173.1 dev` and open the local URL printed by Wrangler. You can also serve the files with `python3 -m http.server 8787 --bind 127.0.0.1 --directory public`.

## Deployment

Run `npx --yes wrangler@4.173.1 deploy` from an authenticated Cloudflare session to deploy to the Worker’s `workers.dev` hostname. The checked-in Wrangler configuration only enables the preview hostname.

The planned source of automatic deployments is Cloudflare Workers Builds, connected to the GitHub repository with the approved production branch, the repository root, a blank build command, and `npx --yes wrangler@4.173.1 deploy` as the deploy command. Static asset requests are free, and the site fits the Workers Free plan and its included build allowance.

## Production architecture

GoDaddy remains the registrar. Cloudflare DNS will host the zone after the full GoDaddy export is reconciled and the nameserver change is approved. Attach the apex to the static Worker using a Cloudflare Custom Domain. Set up an HTTPS-capable proxied `www` hostname and a Cloudflare Single Redirect with status 301 to the apex, preserving the request path and query string. Keep Fastmail, verification records, and the existing blog DNS during migration. Keep the old Netlify deployment available until both production hostnames and preserved services have been verified.

The production domain and Git integration are pending setup. Update this README with the deployed configuration after cutover.
