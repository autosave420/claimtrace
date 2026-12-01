# ClaimTrace

**Check before you share.** An English/Chinese evidence workbench that turns a paragraph into statements, source notes and a portable review. It works locally in the browser, with no account, API key or remote inference.

## Run

Requires Node.js 18+ for the local server and tests. The browser app has no package dependencies.

```sh
npm start
# Open http://127.0.0.1:4318
npm test
npm run evaluate
```

For deployment, serve this folder from any static HTTPS host. `index.html`, `style.css`, `app.js`, `core.js`, `model.js`, `icon.svg`, `sw.js` and `MODEL_CARD.md` are sufficient. Offline files cache after the first successful load; evidence reviews are saved only on explicit request. Direct `file://` opening may disable service workers and storage, so use an HTTP server.

## Try it

1. Select **Try a fictional example**, or paste a paragraph in English or Chinese.
2. Open a statement. Inspect its wording signals and local model score.
3. Read an original source elsewhere. Add its title, exact excerpt, URL and relation to the claim.
4. Record limitations and choose a reviewer assessment. Evidence is required before choosing a supported, mixed or unsupported status.
5. Export Markdown for reading or JSON to continue the review on another device. Use **Save on this device** for explicit local persistence.

The sample is a fictional campus-mobility promotional post. Its figures are invented practice material, not research results. ClaimTrace does not fetch sources or invent citations.

## What's implemented

- Unicode sentence segmentation, with a fallback and a 40-sentence limit.
- A local supervised Naive Bayes checkability model trained on published synthetic data.
- Transparent prompts for numbers, absolute promises, causal language and attributed research.
- Evidence notes that support, challenge or add context, plus reviewer judgments and rationale.
- English/Chinese main interface, explicit local saving, portable JSON import/export and readable Markdown reports.
- Responsive layout, keyboard focus, semantic labels, modal dialogs and an app-shell service worker.
- Unit tests covering segmentation, model behavior, URL sanitization, import validation and export round trips.

Read [MODEL_CARD.md](MODEL_CARD.md) and [evaluation-report.json](evaluation-report.json) before interpreting scores. Synthetic evaluation results do not establish real-world usefulness or accuracy. No real-world user study has been run.

## Architecture

`index.html` + `style.css` provide the interface; `app.js` owns in-memory review state and explicit persistence. `core.js` provides pure analysis/validation/export functions, shared by browser and Node tests. `train.cjs` creates the deployable model. `sw.js` caches only static resources for offline use. The project is dependency-free at runtime.

## AI assistance and authorship

Prepared for 吕佳轩 (Jiaxuan Lv), a Fudan University pharmacy undergraduate, as a solo hackathon prototype with AI assistance for code, synthetic datasets, tests, design and writing. No external advisor, paid dataset, proprietary API, pilot users or clinical validation. Created on 2 December 2026. Hackathon-specific submission and reuse rules must be checked before submitting.

MIT licensed. The license covers this implementation and the included synthetic examples.
