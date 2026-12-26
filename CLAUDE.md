@AGENTS.md

# For Claude

Checked against the repo on 2026-12-26.

- **This repository is public.** Never commit league data, notes, names, keys or account details.
- Start with `RELEASE_AUDIT.md` and `app/docs/PROJECT_STATE.md`.
- `app/AGENTS.md` and the notes in `app/packages/` describe the original template, not this product. The rules above win.
- Stack: React 19, TypeScript, TanStack Start, Cloudflare Workers and D1. Node 22 and Bun.
- Verify, from `app/`: `bun install --frozen-lockfile`, `bun run typecheck`, `bun test tests/*.test.ts`, `bun run build`. Then check the screen at phone and desktop width.
- A push to `main` that touches `app/` deploys to the live site and migrates its database. Use a branch and a pull request.
- ESPN access is read only. Never submit lineups, waivers or trades. Predictions are labelled as estimates.

<!-- realtech-shared:start public -->
## Skill manager: do this before starting any request

Johnathan built these skills to be used. He should never have to name one.

1. **Split the request into outputs.** "Landing page, promo reel and a card" is three outputs.
2. **Match every output to the table.** Use every skill that fits, not only the first one. A named skill (`/name`) always runs.
3. **Load them together.** Call the Skill tool for all matches in the same message, before planning or writing code. Reading a skill's name is not using it.
4. **Say it in one line:** "Using: web-and-app-design, short-form-content." Then start.
5. **Run independent work at the same time**, one helper per output. Keep dependent work in order: plan, design, build, review. One helper owns a file at a time. At most 2 heavy renders at once.
6. **Pass the handoff card** from `studio-core` between skills so nothing is asked twice.
7. **Finish with the check:** the project's verify steps for code, `work-reviewer` for anything he or the public will see.
8. **Recheck when the request changes.** A new message can need a new skill.

Skip the skills for a quick question, a small fix or a rename. Names may show with a prefix such as `anthropic-skills:`. If a skill is not available in this session, say so in one line and carry on with the best alternative. Never pretend it ran.

| When the request involves | Load |
|---|---|
| Any creative work: video, site, design, content, marketing | `studio-core` first, with the skills below |
| Website, landing page, app screen, dashboard, onboarding | `web-and-app-design` + `frontend-design` |
| Charts or numbers on a screen | add `dataviz` |
| Any video, new or edited | `video-toolkit` (it routes the rest) + `video-making` before a render |
| Reel, TikTok or Short: hook, script, captions | `short-form-content` |
| Video made in code: promo, explainer, kinetic type | `code-built-video` |
| His own footage into clips, captions, exports | `shorts-from-footage` |
| Reel that flies through an app's screens | `ui-flythrough-reel` |
| Cartoon story Short | `toon-story-shorts` |
| Him on camera without filming | `johnathan-on-camera` |
| A character added to or swapped into real footage | `character-swap-video` |
| 3D scene, glass look, web hero, game effects, slow 3D page | `code-3d-scenes` (replaces `glass-ui-3d-scenes` and `video-game-feel`) |
| Game characters, faces, movement, props, textures | `game-artistry`, with `code-3d-scenes` |
| A 3D object, printable part or prop | `forma-3d-models` |
| Realistic image or cutaway of a real thing | `realistic-render` |
| Headshot | `headshot-maker` |
| Cards, notes or mailers in his handwriting | `johnathan-handwriting` |
| Resume | `resumebuilder` |
| Word, Excel, PowerPoint or PDF file | `docx`, `xlsx`, `pptx`, `pdf` |
| Google Doc, Sheet or Slides | `google-workspace` |
| Research across many sources | `deep-research` |
| Checking a page, deck or video the way he will see it | `artifact-emulator` |
| New or changed skill | `skill-creator` |
| Cloudflare, Resend or Vercel work | that vendor's own skill, when listed |
| Before he sees it as finished, or it goes public | `work-reviewer` |

Common combinations:

- **New app feature with a screen:** `studio-core` + `web-and-app-design` + `frontend-design`, build, verify, `work-reviewer`.
- **Launch or campaign:** `studio-core`, then `web-and-app-design` (page), `short-form-content` (posts) and the right video skill side by side, then `work-reviewer` on each.
- **App promo reel:** `studio-core` + `video-toolkit` + `short-form-content`, his OK on the story and stills, then `ui-flythrough-reel` or `code-built-video`, then `work-reviewer`.
- **Game work:** `studio-core` + `code-3d-scenes` + `game-artistry`, then `work-reviewer`.

Skills widen the options; they never limit them. Look for newer and better tools too.
<!-- realtech-shared:end -->
