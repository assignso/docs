# Docs repository rules

This repository and its Git history are public. Use only public references, including in authoring instructions. Keep owner mappings and review evidence outside this repository.

## Audience and boundary

- Write for people using Assign and for public API consumers. Describe released behavior, plus
  clearly badged upcoming behavior when approved for public preview.
- Never add internal architecture, implementation reasoning, security analysis, capacity plans,
  incident notes, internal routes, fixture or test modes, credentials, customer data or
  unreleased strategy. Keep these details out of examples, links, downloads and metadata too.
- Don't claim compatibility, conformance, security or performance properties without current
  evidence. Name only clients and platforms whose support has been verified.

## Source-of-truth map

| Page | Source of truth | How to keep it current |
| --- | --- | --- |
| `api/endpoints.md`, `public/openapi.yaml` | `openapi-spec/openapi.yaml` | `npm run generate:api` (never edit by hand) |
| `api/*.md` | Public OpenAPI and approved resource guides | Update in the same change as the contract |
| `mcp/tools.md` catalog | Public tool schemas and capabilities | Update tables; `npm run check:sources` |
| `mcp/*.md` | Published MCP capabilities and approved previews | Update with every exposed MCP capability |
| `cli/commands.md` | Published CLI help and exit codes | Update tables; `npm run check:sources` |
| `cli/*.md` | `assign-cli` README and release notes | Update with each CLI release |
| `branding/*.md`, `public/branding/` | Canonical reviewed public projection in the branding source repository | Export only the admitted files; `npm run check:sources` checks the private pin; `npm test` verifies public digests without private sources |
| `guides/*.md` | Released Web behavior and approved previews | Update with user-visible UI changes |

For each public product operation, use its exact operation ID, method, path and resource tag from the public OpenAPI document. Check the generated [endpoint index](api/endpoints.md) and link the operation reference from its guide. Reuse [shared conventions](api/conventions.md). Describe only operation-specific restrictions and recovery locally. Keep protocol guides separate from product SDK operations.

## Vocs maintenance

For Vocs config, sidebar layout, endpoint content or agent resources, read
[.agents/resources/vocs.md](.agents/resources/vocs.md).

- Author existing content paths; `.vocs-src/`, `.vocs/` and `dist/` are generated.
- Reuse `public/openapi.yaml` for references/embeds. Change semantics in `openapi-spec`, then
  regenerate. Exclude private operations/components; preserve deployment labels.
- Keep `full-static` for Pages. Hosting changes need an accepted decision. Builds skip
  embeddings; validation uses offline data without keys.
- Audit Markdown as well as HTML. Keep maintenance instructions outside published pages;
  preserve URLs and anchors.

## Status badges

Mark behavior that is accepted but not yet deployed on its heading:

```md
## Filtered Task queries <Badge type="warning" text="Awaiting deployment" />
### Saved views <Badge type="warning" text="Upcoming" />
```

Remove the badge in the same change that promotes the behavior to released. Don't write
release-candidate numbers or deployment dates into pages; they go stale.

## Style

- Task-first headings, short paragraphs, second person and present tense. Say what readers need
  to act; link to OpenAPI schemas instead of restating them.
- Keep tables narrow (three columns or fewer where you can) so they fit the content column.
- Use Assign's canonical terms: Workspace (never Organization), Project, Task, Status, Document.
- Code blocks are copy-ready: no prompts (`$`) and no inline output.
- Add frontmatter `description` fields for search and link previews.
- Link between pages with relative paths. `npm run build` fails on dead internal links.

## Before you push

```sh
npm run check:sources   # local only; needs the sibling Assign checkouts
npm test                # offline contract publication checks
npm run check           # markdownlint + Markdown audit + production build
```

For the branding section, use root-relative `/branding` page links: Vocs normalizes the section index without a trailing slash, so sibling links such as `./logos` resolve outside that section. Keep ordinary download paths rooted under `/branding/`.
