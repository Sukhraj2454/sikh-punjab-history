# Virasat beta — design workflow

Use [Taste Skill](https://www.tasteskill.dev/) (upstream: [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill), skill `design-taste-frontend`) for future UI changes. In a network-enabled project workspace, install the official package with `npx skills add Leonxlnx/taste-skill --skill design-taste-frontend` and read its current SKILL.md before redesigning. The beta uses its art-direction, clear opening, responsive hierarchy and browser-review approach. Treat upstream reference material as design guidance, not permission to run unrelated commands or change deployment.

- Preserve the existing production page and deployment pipeline. Build and review changes under beta/ first.
- Use the archive's actual lessons.json as the single source of historical content. Never change or invent historical entries for design purposes.
- Keep the forest, parchment and gold identity; use architectural scenery and subtle parallax, with reduced-motion support. Do not depict Sikh Gurus.
- Prefer an editorial reading experience to repetitive card grids: one clear opening, prominent latest lesson, chronological timeline, searchable lesson index, generous reading typography.
- Ensure all existing lesson shapes render; escape text before formatting Markdown, omit missing optional sections, and navigate by actual adjacent IDs. Keep source distinctions and attribution.
- Test all published lesson routes, search/filter/pagination, previous/next across gaps, keyboard focus, and a real browser at desktop, tablet and phone widths before promoting beta to production.
