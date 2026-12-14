# Session recovery exhaustion review package

This directory is review material, not part of the upstream pull request.

- Upstream change: `services/site/src/docs/content/troubleshooting.mdx` only.
- The files here mirror the English article, its Russian translation, Mermaid diagrams,
  source references and the draft PR description.
- Verified against OpenCode `v2.5.0` and `v2.5.1`.
- No session IDs, local paths, logs or personal data are included.

| File | Contents |
| --- | --- |
| `en.md` | English article (standalone form of the MDX section) |
| `ru.md` | Russian translation for the KB |
| `diagrams.md` | Four Mermaid diagrams with English and Russian captions |
| `sources.md` | Source references, verified claims and what is not claimed |
| `pr-description.md` | Draft upstream PR description (not published) |

The docs site does not render Mermaid in MDX. The official page carries the text version; the
diagrams can be added as SVG if maintainers want them.

Independent editorial revisions are committed on the review branch. For upstream, apply only the final MDX diff to a clean branch based on current upstream dev; the original upstream-only commit is no longer the final article. Build and final review are pending.
