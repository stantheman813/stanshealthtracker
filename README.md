# Descent

A self-contained health-tracking web app. One HTML file, no build step, no server, no
account, no dependencies. Everything lives in the browser.

**Live at:** `stanshealthtracker.netlify.app`

---

## Deploying

This repo is linked to Netlify. Pushing to `main` redeploys automatically, usually in
under a minute.

**To update the app:** edit `index.html` (or edit the modules in `src/` and rebuild —
see below), commit, done.

**To roll back a bad build:** Netlify → **Deploys** tab → pick the last good deploy →
**Publish deploy**. Live again in seconds.

> ⚠️ **Never deploy to a different URL.** Browser storage is domain-scoped. A new
> Netlify site means a new URL, and a new URL orphans every logged day. Always deploy
> into the existing site.

---

## Repo layout

```
index.html      the built app — this is what Netlify serves
src/            the modules it is built from
  BUILD.sh      concatenates the modules into index.html
```

`index.html` is generated. Treat `src/` as the real source and rebuild rather than
editing the built file by hand.

### Rebuilding

```bash
cd src
bash BUILD.sh          # writes ../descent.html and syntax-checks it
```

Then rename/copy the output to `index.html` and commit.

### Build order matters

Later modules reference earlier ones. Do not reorder:

| # | Module | Contains |
|---|--------|----------|
| 1 | `shell.html` | markup, CSS, opening `<script>` |
| 2 | `foods.js` | the 297-food offline database |
| 3 | `core.js` | state, storage, parsers, plate solver, forensics, live search |
| 4 | `ymove.js` | YMove API layer |
| 5 | `engine.js` | adaptive TDEE, achievements, themes |
| 6 | `extras.js` | training programs, photos (IndexedDB), Health/GPX/CSV import |
| 7 | `ui.js` | renderers — home, parse, chart, browser |
| 8 | `ui2.js` | renderers — TDEE, achievements, water, photos, recipes |
| 9 | `wire.js` | event wiring |
| 10 | `wire2.js` | event wiring, newer features |
| 11 | `app.js` | unified Food entry, unified Move logger, AI layer, editable rules |
| 12 | `appwire.js` | wiring for the above — **and the `boot()` call** |

---

## Where the data lives

**In the browser. Nowhere else.** No server, no account, no sync, no company holding it.

- **localStorage**, key `descent.v1` — one JSON blob holding profile, days, meals,
  lifts, reviews, chat, cache, recent, photo metadata
- **IndexedDB**, database `descent-photos`, store `p` — photo binaries only, kept
  separate because images would blow the localStorage quota

### Backups

**Me tab → Export JSON.** That file is the only backup that exists. Export regularly.
To restore on any device: **Me → Import**.

**Photos are not in the JSON export.** They live only on the device that took them.
Save them out of the phone gallery separately if they matter.

---

## API keys

All optional. Entered in the **Me** tab, stored only in that browser, sent only to the
provider they belong to.

| Provider | Auth | Powers |
|---|---|---|
| Open Food Facts | none | always on, no key needed |
| USDA FoodData Central | `api_key` query param | generic whole foods, raw ingredients |
| YMove | `X-API-Key` header | extra food search, recipes |
| Anthropic | `x-api-key` header | AI food parsing, photo logging, coach, all AI panels |

With no keys at all the app still works — it degrades to Open Food Facts plus the
offline database. Missing keys are skipped silently, never errored.

Food search runs all available providers in parallel with individual `.catch`, so one
failing never blocks the others. Failures surface as a list rather than killing the
search.

---

## Architecture notes

### One place to add food

The **Food** tab is the single entry point, with five modes: type it, photo, search,
barcode, browse. Recent, Copy Yesterday and Saved Meals live there too.

Kitchen tools (plate solver, batch compiler) **compute but never log**. They hand off —
"Send to Food →" switches tabs with the result loaded, waiting for confirmation.
Logging happens in exactly one place.

### One place to log training

The **Move** tab loads today's programmed session automatically. "Something else" opens
a picker for every session in the same view. One writer, one key format:
`YYYY-MM-DD:<plan>-<session>-<venue>`.

### AI integration

Anthropic key present → AI is woven through:

- offline parser runs first; anything it can't match goes to Claude instead of failing
- photo food logging via Claude vision
- "Today's read" card on Home
- plateau forensics, TDEE, weekly review and training adjustment each get an AI panel
- coach chat

Every AI surface hides itself when no key is set.

### Personal config is data, not code

Standing orders, training rules and targets are editable in the **Me** tab. Nothing
medical or personal is hardcoded into the source. This keeps the repo shareable and
makes the app usable by someone other than its author.

---

## Hard constraints — learned the painful way

1. **`boot()` must run last**, at the end of `appwire.js`. Everything concatenates into
   a single script, so a throw during boot kills every module after it — silently and
   totally. Calling boot from the middle of the build breaks the whole app.

2. **This cannot run as a Claude artifact.** Artifact sandboxes apply a CSP that blocks
   fetch to every domain except Anthropic's. Four versions were built that way and every
   live-data feature was doomed. It must be a standalone file served over http/https.

3. **Never pass `AbortSignal` into fetch options in a sandboxed context.** It isn't
   structured-cloneable and throws `DataCloneError`. Use `Promise.race` instead —
   `timeLimitP` exists for this and is used everywhere.

4. **`save()` is debounced 300ms.** Anything that reloads state immediately after saving
   must use `saveNow()`. Import silently destroyed itself once because `boot()` re-read
   old localStorage before the debounce fired. `boot(skipLoad)` exists for this.

5. **localStorage is domain-scoped.** See the deploy warning above.

6. **`CSS.escape` in attribute selectors breaks** on ids containing punctuation. Search
   results are keyed by numeric index instead.

7. **Adaptive TDEE must never write to `profile.kcal`.** It reports; the user decides.

8. **Do not remove the plate solver's feasibility branch.** Earlier versions silently
   returned wrong answers instead of saying the targets were impossible.

---

## Bug history — do not reintroduce

| Bug | Symptom | Fix |
|---|---|---|
| `boot()` called mid-build | app dead on load, silently | boot moved to end of `appwire.js` |
| TDZ on `let` across modules | `Cannot access X before initialization` | module-level state uses `var` |
| Two lifting writers | recent sessions showed raw slugs | one writer, `liftName()` resolver |
| `AbortSignal` in fetch | every API call failed | `Promise.race` timeout |
| Debounced save + boot | import silently reverted | `saveNow()` + `boot(true)` |
| No unit for "calorie" | "700 calories" logged 700 **grams** | `CAL_RE` checked first |
| Serving items took raw number | "700 cal of chicken parm" = 700 servings | cap + calorie branch |
| Bare number on eggs | "2 eggs" = 2 grams | `COUNT_G` map |
| JS leftmost regex match | "a dozen eggs" = 1 egg | two-pass `wordCount()` |
| Additive totals only | no way to delete one meal | per-entry `entries[]` array |
| Rolling averages ungated | 28-day average from 3 points | min-sample gate in `avgN` |
| Streak forgave logged misses | streak shown after blowing protein | `streak()` distinguishes unlogged vs missed |
| No floor on macros | negative input → negative totals | `Math.max(0, …)` everywhere |
| Sliced out a live function | `syncEatMode` deleted, app dead | check defined-vs-called after every edit |

---

## Testing

There is no browser in the usual build environment, so the app is tested by booting it
in **jsdom** and driving it programmatically:

```bash
npm install jsdom fake-indexeddb
node deep.js     # every tab, mode, flow, handoff
node api.js      # request shapes and auth headers, no live keys needed
node func.js     # parsers, math, adversarial input
```

Useful structural check after any edit — output must be empty:

```js
const ids  = new Set([...html.matchAll(/id="([^"]+)"/g)].map(m => m[1]));
const used = new Set([...src.matchAll(/\$\('([^']+)'\)/g)].map(m => m[1]));
console.log([...used].filter(i => !ids.has(i)));
```

**Two things this cannot catch:** anything needing real rendering (layout, spacing,
colour on an actual phone) and anything needing a live API key. Those ship untested and
should be described that way rather than claimed working.

---

## Disclaimer

Organizational tool, not medical advice. Review any deficit, supplement or training
decision with a physician.
