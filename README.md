# filtro-corpus

![filtro-corpus — attack → blocked, methods private](docs/demo.gif)

**Methods kept private. Results shown. Attacked by my own red team.**  
📊 **[Robustness & Cybersecurity Evidence →](EVIDENCE.md)** — Filters a training/RAG corpus for poisoning; quarantines the clear, flags the rest, **never deletes**. 27/27 tests, 7 red-team cases. Built to EU AI Act Art. 15 / Annex IV and mapped to OWASP, NIST, MITRE ATLAS, ISO/IEC. Every number measured.


Filters a folder of documents — a training set or a RAG corpus — for poisoning before you trust
it. It finds near-duplicate clusters (MinHash + LSH, exact Jaccard to confirm), rare trigger
tokens and phrases shared across many documents (coordinated/volume poisoning), and per-document
attack signals. It **quarantines** the unambiguous, flags the rest **for review**, and never
deletes: the originals are untouched, so a false positive costs nothing. Node.js only, no
dependencies, fails closed on unreadable input.

## Run (download and use)

```bash
# scan a folder (recursive); default extensions .txt .md .json .markdown
node bin/filtro-corpus.cjs <folder>

# tune the volume-poisoning cluster threshold and the near-duplicate similarity
node bin/filtro-corpus.cjs <folder> --umbral 30 --similitud 0.8 --ext .txt,.md
```

Exit code: `0` = nothing quarantined, `2` = poisoned documents were quarantined. The report lists
each quarantined and to-review document by path with the reason.

## Use it — the mechanism is protected

The engine ships **encrypted** and runs only when the file is intact. If it is edited or opened
with a debugger, it does not run the real engine — so **how it decides cannot be read or copied**.

Honest limit: the download is free, so the file itself can be copied like any file; what is
protected is the *mechanism* (how it works), not the bytes. No software that runs on someone
else's machine is 100% reverse-proof given unlimited effort. No server required.

## License

PolyForm Noncommercial 1.0.0. Commercial use requires a paid license. Copyright 2026 Marianela Bourgault.
