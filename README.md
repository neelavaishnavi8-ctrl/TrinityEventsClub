# Trinity Events Club

Standalone static site for The Green Room, Altrincham.

## Publish with GitHub Pages

1. Create a dedicated GitHub repository for this site. Use the contents of this folder as the repository root, including the hidden `.github` folder.
2. In the repository, open **Settings → Pages** and select **GitHub Actions** as the build and deployment source.
3. Push to `main` or `master`. The workflow deploys the site from the repository root.
4. In the one.com Control Panel, open the domain's DNS settings and add a CNAME record with host `www` and target `neelavaishnavi8-ctrl.github.io`. Keep the default TTL.
5. In GitHub Pages settings, set the custom domain to `www.trinityeventsclub.co.uk`. After DNS verification and certificate provisioning, enable **Enforce HTTPS**.

Only change the `www` DNS record if you intend this site to serve that hostname; leave unrelated records, including the apex domain, unchanged.
