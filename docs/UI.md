# Visual design

The app matches the SigComply web app.

- Dark only (`<html class="dark">`): slate surfaces, an indigo accent, flat
  `rounded-xl border-slate-700 bg-slate-800` cards and the system font stack.
- The shadcn tokens in `src/index.css` carry that palette so the primitives fit. Page markup uses
  the slate and indigo utilities directly.
- Shared pieces live in `src/components/common/`: `PageHeader` (one `h1` per page), `Callout`,
  `Pill`, `CopyField`, the logo, and the class strings in `styles.ts`. Use them before writing new
  markup.
- Status hues mean one thing each: emerald passed, red failed, amber warning, slate neutral.
  Severity has its own scale (`severityTone` in `src/lib/severity.ts`).
- Small text stays at `slate-400` or lighter: `slate-500` fails contrast on these surfaces.

Check the result in a real browser: `docs/WORKFLOW.md` "Verify in the real product".
