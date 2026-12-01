# ClaimTrace model card

ClaimTrace suggests which sentences are checkable statements. It does not determine truth. A reviewer must read sources, attach evidence and choose an assessment.

## Model and implementation

The model is binary-feature multinomial Naive Bayes with Laplace smoothing. Features include lowercased Unicode words, character bigrams, a number indicator and a question indicator. Unseen features are ignored; an entirely unseen input receives a neutral 0.5. The log-likelihood difference is divided by the square root of the number of known features before a sigmoid. This makes scores less extreme, but does **not** calibrate them as probabilities.

`core.js` contains training and inference. `train.cjs` reproducibly creates `model.js` and `evaluation-report.json` without dependencies. No remote model is used. Separate transparent rules identify numerical, causal, absolute and research-attribution wording. The list sorts by an explicit heuristic priority, not a probability that a claim is false. Every sentence remains available, including model-suggested context.

## Data and evaluation

`training.json` has 90 synthetic, AI-assisted author-written examples: 45 checkable statements and 45 opinions, requests or social text. `evaluation.json` has 30 separately written synthetic examples, balanced across both labels, with 20 English and 10 Chinese sentences. Exact sentence overlap is checked by the training script. Both sets share an author and broad style. This is a smoke evaluation, **not an independent benchmark, real-world validation or an unbiased estimate of accuracy**. Consult `evaluation-report.json` for measured results and misclassifications; do not infer clinical, educational or social outcomes from them.

## Limits

- The dataset is tiny, synthetic and limited to English and Chinese. Sarcasm, quotations, implied claims, unfamiliar domains and mixed-language text may fail.
- Checkability differs from correctness. A false claim and a true claim may both be checkable.
- The tool never fetches a source, verifies a quotation, infers source independence or checks publication dates. Evidence notes are supplied by the reviewer and may themselves be wrong.
- Causal words do not establish causation; a number is not a reason to distrust a sentence. Signals are prompts for attention.
- Reviewer judgments are local notes, not professional or authoritative determinations. “Unsupported” means the attached evidence does not establish a claim, not that it is proven false.

## Privacy and security

Inference runs in the browser. Text and reviews are in memory until a user explicitly saves to localStorage or exports. Clearing removes the app's saved review; downloaded exports remain on disk. A shared computer's localStorage is accessible to other users of that browser profile. Opening a source link visits its publisher and uses the browser's normal network stack. No analytics, credentials, remote fonts or API calls are included. Imported evidence URLs are limited to HTTP(S) without embedded credentials; content is escaped before rendering. Service-worker caching stores app assets, not review text.

## Development disclosure

Created on 2 December 2026 for student hackathon preparation. Implementation, synthetic examples, documentation and tests were generated with AI assistance under the account owner's instruction. No external pilot, independent labeling, real user study or measured social impact has been conducted. The owner should review the code and claims before presenting it as their work. There is no competition advisor.
