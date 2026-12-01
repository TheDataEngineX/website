# website - TheDataEngineX.org

The public website of TheDataEngineX (portfolio project P8), built
with Pelican.

We help small businesses know what is true, see what is coming, and
act on it - AI working on their own data, turning it into growth.
The site carries that statement, the three pillars (CLARITY,
FORESIGHT, ACTION), and, as gates pass, the platform's public
evidence.

## Status

Scaffolding stage. The pre-rebuild site content was removed in the
2026-11-30 repository audit; the site configuration, the philosophy
page, and the changelog were rewritten to the current platform and
stand as the holding content. The full site rewrite follows the
first foundation release.

Public claims follow the organization's claims discipline: a
capability is claimed on this site only after its gate passes, and
the claim names its evidence.

## Layout

- `config/` - site configuration (site.yml)
- `content/` - pages and articles
- `templates/`, `themes/` - Pelican presentation
- `pelicanconf.py`, `publishconf.py` - build settings

## Build locally

```bash
uv sync
uv run pelican content
```

Output lands in `output/`. `publishconf.py` carries the production
settings.
