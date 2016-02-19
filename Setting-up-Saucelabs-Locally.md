- Get an account from https://saucelabs.com/opensauce/. I set it to my fork of Terria but I'm not sure if this is necessary. Be careful of this because I started getting spam to my brand new csiro address within half an hour of putting it in their form.
- DON'T bother installing any tunnels or any of that nonsense that it tells you to do. This is actually automatically handled which is pretty sweet.
- Set env variables for SAUCE_USERNAME and SAUCE_ACCESS_KEY using your OS's method for doing that (`export` in bash) using the details from your saucelabs account.
- Run `npm install -g karma-cli` Without this karma will sort of work but give you confusing errors.
- Run `karma start` from the TerriaJS directory.

If you want to narrow down the browsers being run (i.e. only run IE9), you can remove them from `karma.config.js` under `browsers`.