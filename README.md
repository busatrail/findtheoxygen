# findtheoxygen.com

Static site: one `index.html`, posts as markdown. No build step. Hosted on GitHub Pages.

## Structure
```
index.html            the whole site (styles + scripts inline)
CNAME                 custom domain for GitHub Pages
posts/index.json      list of posts (newest first is automatic)
posts/<slug>.md       one markdown file per post
```

## Publishing a post
1. Add `posts/<slug>.md`. Plain markdown. Use `##` for section headings.
2. Add an entry to `posts/index.json`:
   ```json
   { "slug": "<slug>", "title": "Title", "date": "YYYY-MM-DD", "summary": "One or two sentences.", "minutes": 4 }
   ```
3. Commit and push to `main`. Live in about a minute.

Slug rules: lowercase letters, digits, hyphens. Post URL is `findtheoxygen.com/#<slug>`.

## One-time setup
1. Create a public GitHub repo (e.g. `findtheoxygen`) and push these files to `main`.
2. Repo → Settings → Pages → Source: Deploy from branch → `main` / root.
3. GoDaddy → Domain → DNS. Delete the default "Parked" A record and the `www` CNAME, then add:

| Type  | Name | Value                     |
|-------|------|---------------------------|
| A     | @    | 185.199.108.153           |
| A     | @    | 185.199.109.153           |
| A     | @    | 185.199.110.153           |
| A     | @    | 185.199.111.153           |
| CNAME | www  | `<github-username>`.github.io |

4. Back in Settings → Pages: set custom domain `findtheoxygen.com`, wait for the DNS check, then tick **Enforce HTTPS**.
