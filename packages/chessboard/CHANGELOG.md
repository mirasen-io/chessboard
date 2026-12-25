# @mirasen/chessboard

## 1.5.6

### Patch Changes

- 083841a: dependabot: dependency updates for PR #174
- 3f50364: dependabot: dependency updates for PR #176
- 2a61e53: dependabot: dependency updates for PR #177
- 833fb3d: dependabot: dependency updates for PR #180

## 1.5.5

### Patch Changes

- e4311f3: dependabot: dependency updates for PR #164
- e95a99b: dependabot: dependency updates for PR #166
- be61519: dependabot: dependency updates for PR #168
- b6866d8: dependabot: dependency updates for PR #169
- c0fad7a: dependabot: dependency updates for PR #170
- 6293bc2: dependabot: dependency updates for PR #171
- 34cf1c5: dependabot: dependency updates for PR #172

## 1.5.4

### Patch Changes

- d82717b: dependabot: dependency updates for PR #155
- 9927224: dependabot: dependency updates for PR #159

## 1.5.3

### Patch Changes

- 48354b1: dependabot: dependency updates for PR #148

## 1.5.2

### Patch Changes

- bb9e1af: Fix extension event listener cleanup by unmounting extensions before destroying the input adapter.
- fa5f9d7: dependabot: dependency updates for PR #139
- 68eee00: dependabot: dependency updates for PR #141
- 530f01c: dependabot: dependency updates for PR #144
- 6e8859c: dependabot: dependency updates for PR #145

## 1.5.1

### Patch Changes

- 389a732: chore: update deps
- 0dfb7a3: dependabot: dependency updates for PR #137
- a95ffa0: dependabot: dependency updates for PR #138

## 1.5.0

### Minor Changes

- 5c12439: Extend the check extension's `square` input to accept a color (`ColorInput`) in addition to a `SquareString`. When a color is provided, the highlight is placed on that color's king square.

## 1.4.0

### Minor Changes

- 63415ac: feat: add first-party `check` extension for king-in-check square highlighting

  Adds a built-in `check` extension that renders a red radial glow on a consumer-supplied square to indicate a king in check. The board remains rules-agnostic — the highlighted square is entirely determined by the caller.

  ```ts
  board.extensions.check.square = 'e1'; // highlight
  board.extensions.check.square = null; // clear
  ```

  The extension is included in the default built-in set, so no extra registration is needed. The default visual is a red radial gradient (center-to-transparent) rendered below pieces in the `underPieces` slot. Color and opacity are configurable via `createCheck({ color, opacity })`.

### Patch Changes

- 9dda2cf: chore: switch coverage provider from istanbul to v8
- 2c8eea7: dependabot: directory '/', update @ktarmyshov/assert
- 2c8eea7: dependabot: directory '/', update @playwright/test
- 2c8eea7: dependabot: directory '/', update @sveltejs/kit
- 2c8eea7: dependabot: directory '/', update globals
- 2c8eea7: dependabot: directory '/', update jsdom
- 2c8eea7: dependabot: directory '/', update playwright
- 2c8eea7: dependabot: directory '/', update typescript-eslint
- 2c8eea7: dependabot: directory '/', update vite
- 4a6f1d3: dependabot: directory '/', update @sveltejs/vite-plugin-svelte
- 4a6f1d3: dependabot: directory '/', update @types/node
- 4a6f1d3: dependabot: directory '/', update eslint
- 4a6f1d3: dependabot: directory '/', update publint
- 4a6f1d3: dependabot: directory '/', update svelte-check
- 2c8eea7: dependabot: directory '/', update typescript-eslint
- 2c8eea7: dependabot: directory '/', update vite
- 6bf7293: dependabot: directory '/', update es-toolkit
- 6bf7293: dependabot: directory '/', update eslint-plugin-svelte
- 2c8eea7: dependabot: directory '/', update globals
- 4a6f1d3: dependabot: directory '/', update svelte-check
- 6bf7293: dependabot: directory '/', update svelte
- 2c8eea7: dependabot: directory '/', update @sveltejs/kit
- ae1574c: dependabot: directory '/', update @vitest/browser-playwright
- 4a6f1d3: dependabot: directory '/', update eslint
- 4a6f1d3: dependabot: directory '/', update publint
- 6bf7293: dependabot: directory '/', update svelte
- 2c8eea7: dependabot: directory '/', update vite
- dee1c04: dependabot: directory '/', update @changesets/cli from 2.31.1 to 3.0.1
- 4a6f1d3: dependabot: directory '/', update @types/node
- 4a6f1d3: dependabot: directory '/', update eslint
- 2c8eea7: dependabot: directory '/', update typescript-eslint

## 1.3.4

### Patch Changes

- a536d05: dependabot: directory '/', update @ktarmyshov/assert
- a536d05: dependabot: directory '/', update @tailwindcss/vite
- a536d05: dependabot: directory '/', update eslint-plugin-svelte
- a536d05: dependabot: directory '/', update eslint
- a536d05: dependabot: directory '/', update prettier
- a536d05: dependabot: directory '/', update tailwindcss
- a536d05: dependabot: directory '/', update typescript-eslint
- a536d05: dependabot: directory '/', update vite
- a536d05: dependabot: directory '/', update vitest-browser-svelte
- 2043c71: dependabot: directory '/', update @sveltejs/kit
- 2043c71: dependabot: directory '/', update @types/node
- 2043c71: dependabot: directory '/', update vite
- 718a1ed: dependabot: directory '/', update @sveltejs/kit
- 718a1ed: dependabot: directory '/', update @sveltejs/vite-plugin-svelte
- 718a1ed: dependabot: directory '/', update @types/node
- 718a1ed: dependabot: directory '/', update @vitest/browser-playwright
- 718a1ed: dependabot: directory '/', update @vitest/coverage-istanbul
- 718a1ed: dependabot: directory '/', update prettier
- 718a1ed: dependabot: directory '/', update svelte-check
- 718a1ed: dependabot: directory '/', update type-fest
- 718a1ed: dependabot: directory '/', update typescript-eslint
- 718a1ed: dependabot: directory '/', update vite
- 718a1ed: dependabot: directory '/', update vitest
- e080bf8: dependabot: directory '/examples/sveltekit', update vitest-browser-svelte from 2.2.0 to 3.0.0
- 5b7c613: dependabot: directory '/', update @changesets/cli
- 5b7c613: dependabot: directory '/', update @sveltejs/kit
- 5b7c613: dependabot: directory '/', update @tailwindcss/vite
- 5b7c613: dependabot: directory '/', update eslint
- 5b7c613: dependabot: directory '/', update prettier-plugin-tailwindcss
- 5b7c613: dependabot: directory '/', update svelte-check
- 5b7c613: dependabot: directory '/', update svelte
- 5b7c613: dependabot: directory '/', update tailwindcss
- 5b7c613: dependabot: directory '/', update typescript-eslint
- 5b7c613: dependabot: directory '/', update vite
- 7bed657: dependabot: directory '/', update @sveltejs/kit
- 7bed657: dependabot: directory '/', update eslint-plugin-svelte
- 7bed657: dependabot: directory '/', update prettier
- 7bed657: dependabot: directory '/', update publint
- 7bed657: dependabot: directory '/', update svelte
- 7bed657: dependabot: directory '/', update typescript-eslint
- 4156c99: dependabot: directory '/', update @playwright/test
- 4156c99: dependabot: directory '/', update @types/node
- 4156c99: dependabot: directory '/', update es-toolkit
- 4156c99: dependabot: directory '/', update eslint
- 4156c99: dependabot: directory '/', update globals
- 4156c99: dependabot: directory '/', update playwright
- 4156c99: dependabot: directory '/', update svelte-check
- 4156c99: dependabot: directory '/', update svelte
- 9f00be4: dependabot: directory '/', update jsdom from 29.1.1 to 30.0.0

## 1.3.3

### Patch Changes

- b249a16: main-renderer: fix `setConfig` spuriously marking `Board` and `Coordinates` layers dirty (and requesting a render) when only unrelated fields like `drag` or `animation` were patched, or when called with `{}`.

  The check relied on reference-equality of nested config objects across `toMerged` calls — which held under es-toolkit ≤ 1.47.1 by accident (a bug where `toMerged` reused references from `base` for untouched branches). es-toolkit 1.49.0 fixed that, exposing our bad assumption. Switched to structural equality via `isEqual`.

- 7f72b26: dependabot: directory '/', update @ktarmyshov/assert
- 7f72b26: dependabot: directory '/', update @sveltejs/kit
- 7f72b26: dependabot: directory '/', update @vitest/browser-playwright
- 7f72b26: dependabot: directory '/', update @vitest/coverage-istanbul
- 7f72b26: dependabot: directory '/', update eslint-plugin-svelte
- 7f72b26: dependabot: directory '/', update eslint
- 7f72b26: dependabot: directory '/', update prettier-plugin-svelte
- 7f72b26: dependabot: directory '/', update svelte-check
- 7f72b26: dependabot: directory '/', update svelte
- 7f72b26: dependabot: directory '/', update type-fest
- 7f72b26: dependabot: directory '/', update typescript-eslint
- 7f72b26: dependabot: directory '/', update vite
- 7f72b26: dependabot: directory '/', update vitest
- eb0ccf2: dependabot: directory '/', update @sveltejs/kit
- eb0ccf2: dependabot: directory '/', update @tailwindcss/typography
- eb0ccf2: dependabot: directory '/', update @types/node
- eb0ccf2: dependabot: directory '/', update prettier
- eb0ccf2: dependabot: directory '/', update svelte
- eb0ccf2: dependabot: directory '/', update typescript-eslint
- 8633b5a: dependabot: directory '/', update @playwright/test
- 8633b5a: dependabot: directory '/', update @sveltejs/kit
- 8633b5a: dependabot: directory '/', update @tailwindcss/vite
- 8633b5a: dependabot: directory '/', update @vitest/browser-playwright
- 8633b5a: dependabot: directory '/', update @vitest/coverage-istanbul
- 8633b5a: dependabot: directory '/', update es-toolkit
- 8633b5a: dependabot: directory '/', update eslint
- 8633b5a: dependabot: directory '/', update playwright
- 8633b5a: dependabot: directory '/', update prettier-plugin-svelte
- 8633b5a: dependabot: directory '/', update tailwindcss
- 8633b5a: dependabot: directory '/', update typescript-eslint
- 8633b5a: dependabot: directory '/', update vitest
- b249a16: dependabot: directory '/', update @playwright/test
- b249a16: dependabot: directory '/', update @sveltejs/kit
- b249a16: dependabot: directory '/', update es-toolkit
- b249a16: dependabot: directory '/', update globals
- b249a16: dependabot: directory '/', update playwright
- b249a16: dependabot: directory '/', update svelte-check
- b249a16: dependabot: directory '/', update svelte
- b249a16: dependabot: directory '/', update typescript-eslint
- b249a16: dependabot: directory '/', update vite
- 47d3b59: dependabot: directory '/', update @types/node from 25.9.3 to 26.0.1

## 1.3.2

### Patch Changes

- 41c2799: dependabot: directory '/', update @sveltejs/kit
- 41c2799: dependabot: directory '/', update es-toolkit
- 41c2799: dependabot: directory '/', update eslint-plugin-svelte
- 41c2799: dependabot: directory '/', update svelte
- 41c2799: dependabot: directory '/', update typescript-eslint
- 00b1e4f: dependabot: directory '/', update vite
- 857a1b5: dependabot: directory '/examples/sveltekit', update prettier-plugin-svelte from 3.5.2 to 4.0.1
- 1226db9: Fix mobile lifted-piece drag clipping near board edges.

  Scaled mobile drag visuals can intentionally extend outside the board viewport so the dragged piece stays visible under the user's finger. The root SVG and SvelteKit example container now allow those board-local overlay visuals to remain visible without changing layout geometry, pointer mapping, or drag behavior.

## 1.3.1

### Patch Changes

- be0386f: Calibrate the default mobile drag piece scale and add board-level desktop/mobile config presets.

  The mobile main-renderer drag preset now uses a larger lifted piece scale while preserving the existing bottom anchor and offset.

  The root package now also exports `DefaultChessboardDesktopConfig` and `DefaultChessboardMobileConfig`, which combine the matching interaction defaults with the matching main-renderer defaults for easier desktop/mobile preset usage.

- be0386f: Calibrate the default mobile drag piece scale.

  The mobile main-renderer drag preset now uses a larger lifted piece scale, making touch dragging feel closer to common mobile chessboard behavior while keeping the existing bottom anchor and offset.

## 1.3.0

### Minor Changes

- eaed694: Add configurable desktop and mobile drag behavior.

  The board now exposes interaction config APIs through `setInteractionConfig()` and `getInteractionConfig()`, including `drag.liftedActivation.thresholdPx`. This enables desktop-style immediate drag activation and mobile-style delayed drag activation from the same interaction model.

  The first-party main renderer now exposes runtime config APIs through `renderer.setConfig()` and `renderer.getConfig()`. Renderer config now includes dragged-piece visual settings and animation duration:
  - `drag.pieceScale`
  - `drag.pieceAnchor`
  - `drag.pieceAnchorOffsetY`
  - `animation.durationMs`

  The package also exports public desktop/mobile main-renderer defaults from `@mirasen/chessboard/extensions` as `DefaultMainRendererDesktopConfig` and `DefaultMainRendererMobileConfig`.

  Set `animation.durationMs` to `0` to disable piece movement animation by skipping animation creation.

  Custom extension authors may need to update runtime interaction action names and payload fields to the new drag-session naming.

### Patch Changes

- dde200f: dependabot: directory '/', update eslint
- dfe6882: dependabot: directory '/', update typescript from 5.9.3 to 6.0.3
- eb1fcb5: dependabot: directory '/', update @types/node
- eb1fcb5: dependabot: directory '/', update @vitest/browser-playwright
- eb1fcb5: dependabot: directory '/', update @vitest/coverage-istanbul
- eb1fcb5: dependabot: directory '/', update svelte
- eb1fcb5: dependabot: directory '/', update typescript-eslint
- eb1fcb5: dependabot: directory '/', update vitest
- d1da3c1: Prevent fast mouse dragging from triggering native browser drag-and-drop on SVG piece images.

  Browsers can treat SVG images inside pieces as draggable content during quick mouse movement. When that native drag fallback starts, it can interrupt the board's pointer-driven drag flow by causing `pointercancel` / `lostpointercapture` and, in some cases, preventing the board from receiving the expected `pointerup`.

  The board now suppresses native `dragstart` by default when no extension consumes the event, reducing one common source of interrupted fast mouse drags while keeping the existing `lostpointercapture` recovery path for other platform edge cases. `dragstart` remains observable by extensions and does not produce a core interaction action.

## 1.2.4

### Patch Changes

- eccb340: Fix fast drag-and-drop reliability in Chrome and other browsers that may dispatch `lostpointercapture` before or instead of `pointerup`.

  Active drag gestures now remember the pointer button that started them. When that button is released during `lostpointercapture`, the board resolves the gesture through the same terminal release path as `pointerup` instead of cancelling it prematurely.

  This fixes fast drops that could previously return a piece to its source square even when the target was valid, while preserving proper cleanup for fast releases outside the board and for extension-owned drag gestures such as annotations.

## 1.2.3

### Patch Changes

- d8df60e: Fix stale lifted-piece drag cleanup when pointer capture is lost.

  Fast drag gestures released outside the board could leave an active lifted-piece drag session alive if the browser delivered `lostpointercapture` instead of a normal `pointerup`. The input adapter now handles `lostpointercapture`, clears stale pointer tracking, and routes the event through the interaction controller so active drag sessions are cancelled cleanly.

  This prevents dragged pieces from remaining visually attached to the pointer after an outside-board release.

## 1.2.2

### Patch Changes

- 6adedbe: dependabot: directory '/', update @sveltejs/kit
- 6adedbe: dependabot: directory '/', update @types/node
- 6adedbe: dependabot: directory '/', update svelte
- 8b28f59: fix: graceful teardown in events extension unsubscribe during board.destroy()

  `unsubscribeEvent` no longer asserts that the input adapter is alive — if it's already destroyed, unsubscription is a no-op since subscriptions are gone with the adapter.

## 1.2.1

### Patch Changes

- 7f5649f: Update README and documentation entry points for the built-in annotations release.

  The README now describes annotations as part of the default first-party extension baseline, adds a short annotations section, updates the explicit extension-list example, and links to the new documentation hub.

## 1.2.0

### Minor Changes

- 101903a: Add board annotations with square markers, free arrows, live previews, and programmatic annotation APIs.
- 101903a: Refines extension/rendering internals before third-party extension APIs stabilize.

  Breaking for custom extension authors:
  - SVG helper exports were simplified around generic SVG helpers: `createSvgElement`, `createSvgRootElement`, `createSvgDefsElement`, and `clearSvgElementChildren`.
  - `defs` is now an extension-owned top-level `<defs>` slot under the root `<svg>`, instead of a shared `defs-root`.
  - `extensionUnmountBase` now clears the extension-owned slot roots directly and no longer accepts an `extensionId`.

  Board/runtime initialization is now element-first. Most consumers using direct container-based board creation should not need migration changes.

### Patch Changes

- 4ec620b: dependabot: directory '/', update @sveltejs/kit
- 4ec620b: dependabot: directory '/', update eslint
- 4ec620b: dependabot: directory '/', update globals
- 4ec620b: dependabot: directory '/', update svelte-check
- 49760cc: dependabot: directory '/', update @sveltejs/kit
- 49760cc: dependabot: directory '/', update @types/node
- 49760cc: dependabot: directory '/', update publint
- 49760cc: dependabot: directory '/', update svelte-check
- 49760cc: dependabot: directory '/', update typescript-eslint
- 559677e: dependabot: directory '/', update @eslint/compat
- 559677e: dependabot: directory '/', update publint
- 72a1480: dependabot: directory '/', update @playwright/test
- 72a1480: dependabot: directory '/', update @types/node
- 72a1480: dependabot: directory '/', update @vitest/browser-playwright
- 72a1480: dependabot: directory '/', update @vitest/coverage-istanbul
- 72a1480: dependabot: directory '/', update playwright
- 72a1480: dependabot: directory '/', update prettier-plugin-svelte
- 72a1480: dependabot: directory '/', update publint
- 72a1480: dependabot: directory '/', update typescript-eslint
- 72a1480: dependabot: directory '/', update vitest

## 1.1.5

### Patch Changes

- 1256271: Add a subtle default Mirasen board watermark.

## 1.1.4

### Patch Changes

- 86d630d: Link to the React chessboard package from the README.

## 1.1.3

### Patch Changes

- dc95241: Use an explicit ChessJsMoveInput type for chess.js adapter output.

## 1.1.2

### Patch Changes

- 6c108b6: Export public input types for wrapper packages.

## 1.1.1

### Patch Changes

- 8b3781c: dependabot: directory '/', update @ktarmyshov/assert
- 8b3781c: dependabot: directory '/', update es-toolkit
- 8b3781c: dependabot: directory '/', update typescript-eslint
- c877d35: dependabot: directory '/', update jsdom

## 1.1.0

### Minor Changes

- 3956358: Add a stable chess.js adapter with pure move conversion helpers.

### Patch Changes

- 3956358: Fix lifted-drag animation suppression for compound moves.
- 3956358: Fix `onUIMove` so it only fires for committed UI moves.

## 1.0.7

### Patch Changes

- 92c3a69: Fix promotion animation planning when cancelling deferred promotion moves after a previous promotion.
- 92c3a69: Fix piece suppression updates during deferred move animations.

## 1.0.6

### Patch Changes

- e81b3fd: Fix scheduler `flushNow()` so pending frames flush synchronously.

## 1.0.5

### Patch Changes

- 0422020: Fix fast drag-and-drop sometimes leaving a stale drag visual due to an unsynced target square.
- 0422020: Update dependencies
- 0422020: Fix promotion extension to accept renderer-compatible piece URL maps without throwing on extra entries.
- 0422020: Allow createBoard options to configure built-in extensions without direct factory calls.

## 1.0.4

### Patch Changes

- f586eea: Update README integration examples and export move-related public types.

## 1.0.3

### Patch Changes

- 09962d6: Prevent native mobile selection and callout behavior on the board surface and coordinate labels.

## 1.0.2

### Patch Changes

- db4969e: Fix README

## 1.0.1

### Patch Changes

- be927e3: Call `preventDefault()` for board-handled input events to suppress native browser behavior.

## 1.0.0

### Major Changes

- 2609920: First v1.0.0 release with the new extension-driven architecture, built-in chess interaction baseline, promotion flow, and auto-promote support.

### Patch Changes

- 31364b7: dependabot: directory '/', update @sveltejs/kit
- 31364b7: dependabot: directory '/', update @vitest/browser-playwright
- 31364b7: dependabot: directory '/', update eslint-plugin-svelte
- 31364b7: dependabot: directory '/', update svelte
- 2609920: Added promotion and auto-promotion to queen extensions

## 1.0.0-rc.0

### Major Changes

- 2609920: First 1.0 release candidate with the new extension-driven architecture, built-in chess interaction baseline, promotion flow, and auto-promote support.

### Patch Changes

- 2609920: Added promotion and auto-promotion to queen extensions

## 0.1.1

### Patch Changes

- f6ceb99: Fix relative import issues

## 0.1.0

### Minor Changes

- 18dd9f1: Early public release
