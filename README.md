# katrinageddes.com

Personal academic website of Katrina Geddes, published with consent.

- **Built with:** Jekyll on GitHub Pages, using the supported
  [Minima](https://github.com/jekyll/minima) theme (v2.5.1, the version GitHub
  Pages runs). It's restyled in `assets/main.scss` and a few small overrides in
  `_layouts/` and `_includes/` after [chrismorten.com](https://chrismorten.com/):
  warm parchment background (#F5EFDF), Helvetica, bold name top-left, small links top-right,
  section menu on the left, blue italic title links.
- **Preview address:** https://barbermicro.com/katrinageddes.com/
  (barbermicro.github.io/katrinageddes.com redirects there, because the
  barbermicro user site uses the barbermicro.com domain)
- **Final address:** https://katrinageddes.com once the domain is moved (see
  "Connecting katrinageddes.com" below).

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
| Menus, SSRN / Ohio State links, email icon | `_config.yml` |
| Colours, fonts, layout | `assets/main.scss` |

Commit to `main` (or edit the file on github.com) and GitHub Pages rebuilds the
site in about a minute. Progress shows under the repository's **Actions** tab.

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

## Connecting katrinageddes.com

Do this once the domain is in the GoDaddy account.

1. **Verify the domain with GitHub (prevents takeover).** github.com →
   profile picture → **Settings** → **Pages** → **Add a domain** → enter
   `katrinageddes.com`. GitHub shows a TXT record. Add it in GoDaddy (step 2),
   then click **Verify**.
2. **GoDaddy DNS.** In **My Products → katrinageddes.com → DNS**, make sure the
   domain uses GoDaddy's default nameservers. Then delete any old `A` /
   `CNAME` records for `@` and `www`, and add:

   | Type  | Name  | Value                   |
   |-------|-------|-------------------------|
   | A     | @     | 185.199.108.153         |
   | A     | @     | 185.199.109.153         |
   | A     | @     | 185.199.110.153         |
   | A     | @     | 185.199.111.153         |
   | AAAA  | @     | 2606:50c0:8000::153     |
   | AAAA  | @     | 2606:50c0:8001::153     |
   | AAAA  | @     | 2606:50c0:8002::153     |
   | AAAA  | @     | 2606:50c0:8003::153     |
   | CNAME | www   | barbermicro.github.io   |
   | TXT   | @     | `google-site-verification=ZUBaiaZsbz9Exvs1lnXN1k5ZTyCx63HNVsoHzlU-P5g` (keeps her Google Search Console verification) |

   Don't add a wildcard (`*`) record.
3. **GitHub Pages.** This repository → **Settings → Pages → Custom domain** →
   `katrinageddes.com` → **Save**. GitHub commits a `CNAME` file to the
   repository for you. When the DNS check passes (minutes to a few hours),
   tick **Enforce HTTPS**. The certificate can take up to an hour to be issued.
4. **Check** https://katrinageddes.com, https://www.katrinageddes.com and
   http://katrinageddes.com. All three should land on the new site.

No other change is needed: `baseurl` isn't set in `_config.yml`, so GitHub
Pages serves the site from `/` automatically once the custom domain is on.
