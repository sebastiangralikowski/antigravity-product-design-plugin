# Product Design (Antigravity Plugin)

> **Note:** This is a re-created copy of OpenAI's `product-design` plugin (v0.1.56), adapted to run natively as an Antigravity plugin using Antigravity's built-in `browser` and `image-generator` subagents.

Turn early product ideas, live URLs, and static screenshots into interactive web and mobile prototypes teams can review, refine, and share.

## Installation

Clone directly into your Antigravity global plugins directory:

```bash
git clone https://github.com/sebastiangralikowski/antigravity-product-design-plugin.git ~/.gemini/config/plugins/product-design
```

Antigravity will automatically discover the plugin and all 10 skills on the next turn.

## Skills Included

| Skill | Purpose |
| --- | --- |
| `product-design` | Router for Product Design workflows |
| `product-design-user-context` | Save and recall product URLs, Figma files, screenshots, tokens, and preferences |
| `product-design-get-context` | Confirm the minimum design brief and play back defaults before ideation or building |
| `product-design-research` | Source-grounded UX research on user friction and product pain points |
| `product-design-audit` | Screenshot-backed UX, design, and accessibility audits of product flows |
| `product-design-ideate` | Generate 3 distinct visual directions using Antigravity's `image-generator` subagent |
| `product-design-url-to-code` | Clone a live URL into an editable local Vite prototype using the `browser` subagent |
| `product-design-image-to-code` | Turn a chosen mockup, screenshot, or Figma frame into a faithful interactive prototype |
| `product-design-design-qa` | Visually compare the built prototype against its source visual target before handoff |
| `product-design-share` | Deploy a verified prototype using your chosen hosting target (Cloudflare, Netlify, Vercel, etc.) |

## Bundled Templates

- `templates/prototype` — Vite + React starter for web/desktop prototypes
- `templates/mobile-app` — Interactive mobile device shell (iPhone / Pixel 10 frames, status bar, keyboard dock, `FlowStack`)

## Native Antigravity Integrations

- **Browser inspection & preview**: Uses Antigravity's built-in `browser` subagent (and optional Chrome DevTools plugin when needed)
- **Visual ideation & assets**: Uses Antigravity's built-in `image-generator` subagent
- **Saved context**: Stored locally at `~/.gemini/config/state/plugins/product-design/user-context.md`
