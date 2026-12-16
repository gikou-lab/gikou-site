This is an EmDash site -- a CMS built on Astro with a full admin UI.

## サイト・名刺を編集する前に

ホームページ、ロゴ、名刺の作業では、最初に [デザイン仕様書](design/README.md) を読む。名刺は [名刺の仕様と編集手順](design/business-card/README.md)、ロゴは [素材一覧](design/brand/README.md) も確認する。書体・色・寸法を変更したら対応する仕様書を同時に更新する。個人情報入りの名刺は `design/business-card/private/` に保管し、GitとWeb配信の対象から外す。

## Commands

```bash
pnpm dev              # Start the Astro dev server
npx emdash types      # Regenerate TypeScript types from a running site
```

The admin UI is at `http://localhost:4321/_emdash/admin`.

## Key Files

| File                     | Purpose                                                                            |
| ------------------------ | ---------------------------------------------------------------------------------- |
| `astro.config.mjs`       | Astro config with `emdash()` integration, database, and storage                    |
| `src/live.config.ts`     | EmDash loader registration (boilerplate -- don't modify)                           |
| `seed/seed.json`         | Schema definition + demo content (collections, fields, taxonomies, menus, widgets) |
| `emdash-env.d.ts`        | Generated types for collections (auto-regenerated on dev server start)             |
| `src/layouts/Base.astro` | Base layout with EmDash wiring (menus, search, page contributions)                 |
| `src/pages/`             | Astro pages -- all server-rendered                                                 |

## Skills

Agent skills are in `.agents/skills/`. Load them when working on specific tasks:

- **building-emdash-site** -- Querying content, rendering Portable Text, schema design, seed files, site features (menus, widgets, search, SEO, comments, bylines). Start here.
- **creating-plugins** -- Building EmDash plugins with hooks, storage, admin UI, API routes, and Portable Text block types.
- **emdash-cli** -- CLI commands for content management, seeding, type generation, and visual editing flow.

## Documentation

The EmDash docs are available as an MCP server at `https://docs.emdashcms.com/mcp`. When you need to verify an API, hook, config option, field type, or pattern, call `search_docs` against the live documentation rather than relying on training-data recall. The docs reflect current behaviour; assumptions may not.

This template ships with `.mcp.json`, `.cursor/mcp.json`, and `.vscode/mcp.json` so Claude Code, Cursor, and VS Code auto-discover the docs server. Other tools (OpenCode, Windsurf, etc.) need a manual one-time setup -- see [docs.emdashcms.com/docs-mcp](https://docs.emdashcms.com/docs-mcp).

## Rules

- All content pages must be server-rendered (`output: "server"`). No `getStaticPaths()` for CMS content.
- Image fields are objects (`{ src, alt }`), not strings. Use `<Image image={...} />` from `"emdash/ui"`.
- `entry.id` is the slug (for URLs). `entry.data.id` is the database ULID (for API calls like `getEntryTerms`).
- When Astro's cache is enabled, pass content-query hints to `Astro.cache.set(cacheHint)`. Use the `WithCacheHint` variants for site settings, menus, taxonomies, and widget areas rendered by cached routes.
- Taxonomy names in queries must match the seed's `"name"` field exactly (e.g., `"category"` not `"categories"`).

## 公開ページと実装

- `/` は EmDash の home、`/works` と `/privacy` は各 slug のページ。共通の表示は `src/components/PageView.astro` と `src/layouts/Base.astro`、404 は `src/pages/404.astro` にある。
- ページの本文は EmDash の pages にある。title とマーケティングブロックの content、Portable Text の body を使う。ヘッダーとフッターのリンクは `src/site.config.ts` で管理する。
- Web の書体は `astro.config.mjs`、見た目の調整は `src/styles/theme.css` にまとめる。初期値の `tokens.css` と共通レイアウトの `Base.astro` は見た目だけの調整では変更しない。

## Schema

- `pages` collection: `title`, `content` (a first-class `blocks` field), `body` (Portable Text).
- No taxonomies.
- Four menus: `primary`, `footer_product`, `footer_company`, `footer_support`.

Site settings have `title` and `tagline`. Title renders in the header; tagline is used in the footer / metadata.

## Marketing blocks

The seed declares five versioned block types. Editors add, reorder, duplicate, and edit them with the built-in blocks field editor. `MarketingBlocks.astro` maps the generated `PageContentBlock` union to `src/components/blocks/{Hero,Features,Testimonials,Pricing,FAQ}.astro` with `defineBlockComponents()`.

| Block                    | Fields                                                                                                                 |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------- |
| `marketing_hero`         | `anchor_id`, `headline`, `subheadline`, flattened primary and secondary CTA label/URL pairs, `image`, `centered`       |
| `marketing_features`     | `anchor_id`, `headline`, `subheadline`, repeater of `{ icon, title, description }`                                     |
| `marketing_testimonials` | `anchor_id`, `headline`, repeater of `{ quote, author, role, company, avatar }` where `avatar` is an image field       |
| `marketing_pricing`      | `anchor_id`, `headline`, repeater of `{ name, price, period, description, features, cta_label, cta_url, highlighted }` |
| `marketing_faq`          | `anchor_id`, `headline`, repeater of `{ question, answer }`                                                            |

Constraints worth remembering:

- Block fields cannot contain nested object groups, so CTA labels and URLs remain sibling fields.
- Repeaters cannot contain nested repeaters. Pricing features therefore remain one multiline text value, split on newline by the renderer.
- Hero and testimonial media are EmDash image fields. Render them with `<Image>` from `emdash/ui`, not a raw URL.
- The Hero block uses `/gikou-yosegi.svg` when no image is set and the layout is not centered.
- Every stored block has immutable `_type`, `_version`, and `_key` values. Components receive the generated value as `value` plus `index` and `blockKey`; do not treat blocks as Portable Text nodes.
- Render stored CTA URLs through `sanitizeHref()` even when their field validation rejects unsafe-looking values.
- Icons in the Features block come from a fixed set: `zap, shield, users, chart, code, globe, heart, star, check, lock, clock, cloud`. Pick from that list.

## Visual character

Use [the design specification](design/README.md) for the current logo, flat light palette, typography, layout, and responsive checks. Shared section classes include `.section-header`, `.section-headline`, `.section-subheadline`, and `.icon-tile`. Keep the CMS image override intact.

## What not to do

- Don't write stock SaaS copy: "Build products people actually want", "Elevate your workflow", "The all-in-one platform for modern teams". These are placeholder. Write what the product actually does, for whom, with one specific outcome.
- Don't ship more than three pricing tiers. Three is the default for a reason -- more makes choice harder, not easier.
- Don't use icon and stock photo combos that fight each other. Pick illustration _or_ photography, not both.
- Use the solid brand colors from the theme for buttons and links.
- Don't add a hero block followed immediately by another hero block. One hero, then features / testimonials / pricing / FAQ in some order.
- Don't replace the `marketing_pricing` block with a hand-coded table. The block is the data shape downstream renderers expect.
