# Spitshine.dev site

This repository holds the public website for `spitshine.dev`. GitHub Pages publishes the site from the `main` branch and the repository root.

## Custom domain

- `spitshine.dev` is the canonical domain.
- `www.spitshine.dev` redirects to `spitshine.dev`.
- The `CNAME` file in the repository root sets the custom domain to `spitshine.dev`.

## DNS layout

Cloudflare DNS holds the records for the `spitshine.dev` zone. All GitHub Pages records are DNS-only (not proxied), so that GitHub can provision the TLS certificate.

| Name | Type | Value |
| --- | --- | --- |
| `@` | `A` | `185.199.108.153` |
| `@` | `A` | `185.199.109.153` |
| `@` | `A` | `185.199.110.153` |
| `@` | `A` | `185.199.111.153` |
| `@` | `AAAA` | `2606:50c0:8000::153` |
| `@` | `AAAA` | `2606:50c0:8001::153` |
| `@` | `AAAA` | `2606:50c0:8002::153` |
| `@` | `AAAA` | `2606:50c0:8003::153` |
| `www` | `CNAME` | `spit-shine.github.io` |

Do not change the Email Routing MX and TXT records in this zone. Those records are not part of the website.

## Files

- `index.html`: the landing page.
- `CNAME`: the custom domain for GitHub Pages.
- `README.md`: this document.

## References

- [GitHub Pages custom domains][pages-domains]
- [Managing a custom domain for your GitHub Pages site][manage-domain]
- [Spitshine on GitHub][org]

[pages-domains]: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site
[manage-domain]: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site
[org]: https://github.com/spit-shine
