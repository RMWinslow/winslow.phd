# Notes

This repo holds the site served at https://winslow.phd. It is a GitHub Pages
project site with its own custom domain, set by the `CNAME` file. That domain
overrides the default subdirectory path (www.rmwinslow.com/winslow.phd), which
is where the site would otherwise appear because the user site
(`RMWinslow.github.io`) uses www.rmwinslow.com.

The domain is registered with Cloudflare. Its DNS records point the apex at
GitHub Pages' IP addresses and are set to "DNS only" (not proxied), so that
GitHub can issue the HTTPS certificate.

As of November 2026 the page is a placeholder. The user may later turn the
domain into a redirect to www.rmwinslow.com, or make it the main domain.
