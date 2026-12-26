# Mouthful

Static site: `index.html` (cards inlined) and `cards.json`.

## Deploying
After every change to the site, commit, push to main, then deploy the Worker yourself without asking:

    npx wrangler deploy

That updates https://mouthful.johnnyhawk.org (and mouthful.johnnyhawk.workers.dev). Pushing to main also updates the GitHub Pages copy at https://johnnyhawk02.github.io/mouthful/. `.assetsignore` keeps repo files like this one out of the deploy. If cards.json changes, keep the copy inlined in index.html in step.

The app shows no version number, so there's none to report after a deploy.
