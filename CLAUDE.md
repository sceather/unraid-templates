# unraid-templates (sceather/unraid-templates)

Public Unraid Docker container templates, published through Community Applications (CA).
Anyone can install them. They are not NetFlex config and are not deployed to NetFlex.
The shared rules are in `../CLAUDE.md`. NetFlex-specific facts there don't apply to template contents.

## Layout

```
📁 unraid-templates/
├── 📄 ca_profile.xml               <-- CA maintainer profile (icon + blurb)
├── 📄 <app>.xml                    <-- one template per app, at the repo root
├── 📁 images/                      <-- icons referenced by templates via raw GitHub URLs
├── 📁 configs/
│   └── 📄 unraid-template.xml      <-- blank starting point for a new template
└── 📄 README.md                    <-- points to the GitHub wiki (docs live there)
```

## Rules

- These files are public and are installed by other people. Keep them generic:
  - Use default paths such as `/mnt/user/appdata/<app>`, never NetFlex paths (`/mnt/cache_ssd/...`).
  - No NetFlex IPs, custom network names, or local icon paths.
  - Never put secrets in them, even as defaults. Sensitive variables use `Mask="true"` and an empty default.
- Users and CA fetch icons and templates from
  `https://raw.githubusercontent.com/sceather/unraid-templates/refs/heads/main/...`.
  Renaming or moving a published file breaks existing installs, so keep the old path or point to the new one.
- Templates use `<Container version="2">`. Each `<Config>` has `Name`, `Target`, `Default`, `Mode`,
  `Description`, `Type`, `Display`, `Required` and `Mask`, and its value. Copy
  `configs/unraid-template.xml` to start a new one.
- A new template's `<TemplateURL>` must be its own raw URL
  (`https://raw.githubusercontent.com/sceather/unraid-templates/refs/heads/main/<app>.xml`).
- Escape XML in `<Overview>` (`&amp;`, `&lt;`). Line breaks in it are written `&#13;`.
- Check XML before committing, e.g. `[xml](Get-Content file.xml -Raw)` in pwsh (or `xmllint --noout file.xml`).
- `<Icon>`: a public URL anyone can reach (a raw GitHub URL into `images/`, or the selfh.st CDN as
  `selfhst-icons.xml` does). Never `http://192.168.1.223:4050/...`: that's NetFlex's private icon server.
- Adding or removing a template: update the table in `README.md` (template, what it is, wiki guide link).
- Commit message format: `<app>: what changed`.
- Not here: NetFlex's own containers. Those are compose stacks in `../unraid-stacks`; NetFlex runs
  `selfhst-icons` as a stack, not from this template.
- Longer docs (setup guides) go in the GitHub wiki, not here.
