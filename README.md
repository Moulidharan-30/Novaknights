# Nova Knights website handoff

This is the final single-file website package for Git and static hosting.

- `index.html` is the only page. Its CSS and JavaScript are embedded.
- `nova-knights-logo.svg` is the vector logo used in the page and favicon.
- `nova-knights-logo.png` is the supplied PNG logo.

For static hosting, publish this folder as-is with no build command. Add `novaknights.in` as a custom domain in your hosting dashboard and apply the DNS records that dashboard provides at your registrar. For Git deployment, commit and push the files in this folder, then point your host to the repository root.
