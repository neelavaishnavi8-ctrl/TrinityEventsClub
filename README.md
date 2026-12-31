# Trinity Events Club

Standalone static site for The Green Room, Altrincham.

## Publish with GitHub Pages

1. Create a dedicated GitHub repository for this site. Use the contents of this folder as the repository root, including the hidden `.github` folder.
2. In the repository, open **Settings → Pages** and select **GitHub Actions** as the build and deployment source.
3. Push to `main` or `master`. The workflow deploys the site from the repository root.
4. In Cloudflare DNS, add or update the `www` record as a CNAME to `<github-owner>.github.io` and set it to **DNS only**. Replace `<github-owner>` with the account or organization that owns the repository.
5. Set the Pages custom domain to `www.trinityeventsclub.co.uk`. After DNS verification and certificate provisioning, enable **Enforce HTTPS**.

Only change the `www` DNS record if you intend this site to serve that hostname; leave unrelated records, including the apex domain, unchanged.
