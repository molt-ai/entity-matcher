# Entity Matcher

Multi-layer entity matching engine that determines if two strings refer to the same underlying thing — even when wording, structure, or context differs completely.

**96% accuracy** on 74 edge cases across business names, addresses, people, misspellings, prediction markets, and unstructured text.

## Why

Traditional fuzzy matching (Jaro-Winkler, Levenshtein) fails as soon as:
- Synonyms appear ("BTC" vs "Bitcoin")
- Negation matters ("shutdown" vs "no shutdown")
- Context changes ("Trump wins" vs "Republican wins")
- Formats differ ("$100k" vs "one hundred thousand dollars")

Entity Matcher uses 5 layers to handle all of these — and it's **free** (runs entirely local, no API).

## Quick Start

```bash
npm install entity-matcher
```

```javascript
import { EntityMatcher } from 'entity-matcher';

const matcher = new EntityMatcher();
await matcher.warmup(); // loads local embedding model (~130MB, one-time download)

// Basic matching
const result = await matcher.match("Trump wins presidency", "Republican wins 2024");
// { score: 0.83, relationship: 'implies', confidence: 0.85 }

const result2 = await matcher.match("Government shutdown", "No government shutdown");
// { score: 0.87, relationship: 'inverse', confidence: 0.85 }

const result3 = await matcher.match("McDonald's Corporation", "McDonalds Corp");
// { score: 0.77, relationship: 'equivalent', confidence: 0.85 }
```

## Relationships

| Relationship | Meaning | Example |
|-------------|---------|---------|
| `identical` | Same thing, same wording | "Bitcoin" ↔ "Bitcoin" |
| `equivalent` | Same thing, different wording | "BTC" ↔ "Bitcoin" |
| `implies` | A true → B must be true | "Trump wins" → "Republican wins" |
| `implied_by` | B true → A must be true | "Republican wins" → (doesn't guarantee) "Trump wins" |
| `inverse` | A true → B must be false | "Shutdown" ↔ "No shutdown" |
| `related` | Same domain, different claims | "Trump wins" ↔ "Trump approval > 50%" |
| `unrelated` | Nothing in common | "Trump wins" ↔ "Bitcoin > $100k" |

## Layers

| # | Layer | Cost | What it catches |
|---|-------|------|----------------|
| 1 | **Normalize** — abbreviations, aliases, word-to-number | Free | "BTC"→"Bitcoin", "P&G"→"Procter Gamble", "4k"→"4000" |
| 2 | **Token similarity** — Jaccard + overlap on word sets | Free | Rewordings, reorderings |
| 3 | **Structural extraction** — entities, actions, thresholds, dates, polarity | Free | Logical relationships (implies, inverse, subset) |
| 4 | **Semantic embeddings** — BGE-base-en-v1.5 (768-dim, local ONNX) | Free | Paraphrases, different vocabulary |
| 5 | **Edit distance** — normalized Levenshtein | Free | Typos, misspellings |

## API

### `matcher.match(a, b)` → async
Full match with all layers including semantic embeddings.

### `matcher.matchSync(a, b)` → sync
Fast match without embeddings. Good for high-throughput scanning.

### `matcher.findMatches(query, candidates)` → async
Find matches for a query against a list of candidates. Returns sorted by score.

### `matcher.findRelationships(entities)` → async
Find all pairwise relationships in a list. Great for finding arbitrage, deduplication, or conflicts.

### `findCombinatorialArbs(markets)` → async
Specialized: finds pricing violations in prediction markets based on logical relationships.

## Use Cases

- **Prediction market arbitrage** — "Trump wins" at 60¢ but "Republican wins" at 55¢? That's free money.
- **Data deduplication** — merge records that refer to the same entity across systems
- **Address matching** — "123 Main St, Apt 4B, NYC" = "123 Main Street, Unit 4B, New York City"
- **Business name resolution** — "P&G" = "Procter & Gamble" = "Procter and Gamble Co"
- **Person matching** — "Bill Gates" = "William Gates", typo-tolerant
- **Content deduplication** — same article/claim in different words

## Test Results (96% — 71/74)

| Category | Score |
|----------|-------|
| Business Names | 12/12 |
| Addresses | 7/7 |
| Person Names | 9/9 |
| Negation & Inverse | 9/9 |
| Implication Logic | 5/7 |
| Temporal Matching | 4/5 |
| Unstructured/Semantic | 8/8 |
| Misspellings & Typos | 5/5 |
| Structured ↔ Unstructured | 5/5 |
| Ambiguous & Tricky | 7/7 |

## License

MIT
