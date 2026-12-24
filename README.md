# katrinageddes.com

Personal academic website of Katrina Geddes, published with consent.

- **Address:** https://katrinageddes.com. `www.katrinageddes.com` and the
  old preview address (barbermicro.com/katrinageddes.com) both redirect there.
- **Built with:** Jekyll on GitHub Pages, using the supported
  [Minima](https://github.com/jekyll/minima) theme (v2.5.1, the version GitHub
  Pages runs). It's restyled in `assets/main.scss` and a few small overrides in
  `_layouts/` and `_includes/` after [chrismorten.com](https://chrismorten.com/):
  warm parchment background (#F5EFDF), Helvetica, bold name top-left, small
  links and icons top-right, section menu on the left, blue italic title links.

The page addresses match the old WordPress site (`/biography/`,
`/publications/`, `/cv/`), so existing links keep working after the switch.
The old Works in Progress page was retired, so `/works-in-progress/` now
shows the site's "page not found" message.

## Editing the site

| To change… | Edit |
|---|---|
| Publication list | `_data/publications.yml` |
| Home page text | `index.md` |
| Biography | `biography.md` |
| Teaching | `teaching.html` |
| CV | replace `assets/Katrina-Geddes-CV.pdf` (keep the file name) |
| Menus, SSRN / Ohio State / LinkedIn links, email icon | `_config.yml` |
| Colours, fonts, layout | `assets/main.scss` |

Commit to `main` (or edit the file on github.com) and GitHub Pages rebuilds the
site in about a minute. Progress shows under the repository's **Actions** tab.

Leave the `CNAME` file alone. It tells GitHub Pages to serve the site at
katrinageddes.com, and deleting it takes the custom domain off.

### Adding a publication

Copy an entry in `_data/publications.yml` and edit it. Entries show in file
order, so put new ones at the top of their section:

```yaml
    - title: "Title of the Article"
      url: "https://papers.ssrn.com/sol3/papers.cfm?abstract_id=0000000"
      citation: "12 Some L. Rev. 345 (2027)"
```

- `authors` is optional and defaults to "Katrina Geddes".
- `url` is optional; without it the title is shown unlinked.
- Wrap a case name in asterisks (`*Eli Lilly v. Canada*`) to set it upright
  inside the italic title.

Sections marked `hidden: true` at the bottom of the file (conference
proceedings, an amicus brief, SSRN working papers and 2017–18 public-health
pieces) were found on SSRN, Crossref and OpenAlex but weren't on Kat's own
list. Delete a section's `hidden: true` line to publish it.

## Previewing on your own computer (optional)

```bash
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000.

## The domain and DNS (Cargo)

katrinageddes.com is registered through **Cargo** (cargo.site) in Kat's Cargo
account; the registrar behind Cargo is eNom. It renews automatically every
**June 29** for about **$17 a year**. Keep the card on that account current:
if a renewal fails the domain expires, and getting it back later costs a much
larger "redemption" fee.

### DNS records

DNS is managed in Cargo: cargo.site → profile icon → **Account Settings →
Domain Names** → **···** next to katrinageddes.com → **Edit DNS**. It should
contain:

| Type  | Host | Value | Purpose |
|-------|------|-------|---------|
| A     | @    | 185.199.108.153 | GitHub Pages |
| A     | @    | 185.199.109.153 | GitHub Pages |
| A     | @    | 185.199.110.153 | GitHub Pages |
| A     | @    | 185.199.111.153 | GitHub Pages |
| CNAME | www  | barbermicro.github.io | `www` address (GitHub redirects it to the main address) |
| TXT   | _github-pages-challenge-barbermicro | (GitHub's verification code) | Proves the domain is barbermicro's on GitHub. **Keep it**; GitHub re-checks it. |
| TXT   | @    | google-site-verification=… | Kat's Google Search Console verification |

Cargo also publishes its own `cargo-domain=purchased` TXT record, which isn't
shown in the editor. Leave it alone. Notes on Cargo's DNS:

- Cargo can't add AAAA (IPv6) records, so the site is reached over IPv4 only.
  That works for every visitor.
- Every record has a fixed one-hour TTL, so changes can take up to an hour to
  reach everyone.
- Don't add a wildcard (`*`) record.

### GitHub settings

- **This repository → Settings → Pages:** source is "Deploy from a branch",
  `main` / `(root)`. Custom domain is `katrinageddes.com`, and **Enforce
  HTTPS** should be ticked. GitHub issues and renews the HTTPS certificate
  itself.
- **github.com/settings/pages** (the barbermicro account): katrinageddes.com
  is listed as a verified domain. That stops any other GitHub account from
  using it.
- `baseurl` and `url` are deliberately not set in `_config.yml`; GitHub Pages
  fills them in from the custom domain.

### If something looks wrong

- **"DNS check unsuccessful" in Settings → Pages,** right after a DNS change:
  GitHub is usually still using a cached copy of the old records. Wait up to
  an hour, then click **Check again**. Don't remove and re-add the custom
  domain unless it stays stuck for several hours.
- **The site shows something else entirely:** check the records in Cargo
  against the table above.
- **Moving the domain to another registrar later:** recreate the records
  above at the new registrar before or as you switch its nameservers. Once
  the domain leaves Cargo, Cargo's DNS stops serving it.
