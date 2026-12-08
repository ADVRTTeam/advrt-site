# advrt-site

Astro static site for advrt.co.uk, deployed by Netlify from `main`.

## Standing instructions

- **AIBox images:** always use the cheapest image model that still gives a
  good result. Gemini flash-lite (about 62 credits a picture) is the default.
  Gemini 3 Pro (about 250) and Recraft vector (about 560) only when
  deliberately chosen and the reason is stated. The weekly cover box
  (`6af396e7660e759e00945279`) already renders on the cheapest tier and costs
  about 70 credits a row, whatever its run estimate says.
- This repository is public. Secrets live only in Netlify environment
  variables, and working drafts stay in the gitignored `drafts/` folder.

The weekly blog run, including its content rules, is
`.claude/skills/weekly-content/SKILL.md`.
