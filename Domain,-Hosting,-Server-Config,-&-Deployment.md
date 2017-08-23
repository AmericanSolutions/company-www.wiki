## Domain 

Domain purchased through name.com under cory's acct.

## SSL/HTTPS

letsencrypt certbot was used and a cron job is setup to run weekly. https://certbot.eff.org/#ubuntutyakkety-nginx

## Hosting & Server

We're currently running on a digitalocean.com droplet with nginx & php configured.

A record is added in the DO networking config with the needed subdomain names as well.

### Nginx

Nginx is configured w/ subdomains on the server in the config files located `/etc/nginx/sites-enabled/` and serving TLD and sub domains from `/var/www/public`, `/var/dev/public` & `/var/[subdomain name]`.

> Note: since both www and dev directories in `/var` they must keep the structure to have or build to `/public` in the repo project directory so they are served by nginx.

## Deployment

This repository has a git webhook setup to hit `git.americandevshop.com/git-receive-hook.php` which will handle the "build/deploy" process in the file `/var/git/git-receive-hook.php`. This is triggered on branches `master` & `develop`. 

#### Npm run deploy

The git hook on the server will run `npm run deploy` from the PHP `shell_exec()` command in both `master` and `develop` repo directories. Any pre-processing, compiling, minifying, etc. can be done in that script.