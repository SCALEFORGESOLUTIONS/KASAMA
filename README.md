# KASAMA® Relationship CRM · pages

Internal pages for the KASAMA® relationship CRM, served by GitHub Pages at
https://scaleforgesolutions.github.io/KASAMA/

| Page | Address | What it is |
|---|---|---|
| Release | `crm/release/` | PRD 2.0 (17 Dec 2026). The single source of truth for scope, releases, build options and cost. `crm/release/engineer-brief/` is the quote request for the engineer. |
| Report | `crm/report/` | Report and plan 4.1 (17 Dec 2026). Where the build stands, what is needed and by when. The 8 Dec plan is an archived tab inside it. |
| Staging | `crm/staging/` | The next draft of the release, while it is reviewed. Empty between versions. |
| Archive | `archive/<page>-<version>-<date>/` | Previous versions, unchanged. |

`whatsapp-crm-plan/` is the report's old address and redirects to `crm/report/`.

## Versioning

- A new release version is drafted in `crm/staging/`. When approved it replaces `crm/release/`, and the previous release is copied to `archive/` with its version and date.
- The report is updated in place and its version number bumped. Each previous version is copied to `archive/` first.
- Fonts and logos live in `assets/` and are shared by every page.
