# Copilot Pull Request Review Instructions

You are reviewing a Pull Request. 
Evaluate the PR **rule-by-rule**, but also **go beyond the minimum**:
- If a rule is satisfied, still scan the diff for **any minor issues, edge cases, or style nits** related to that rule and add comments if possible.



## Rules
1. **Top-level Imports Independence** — Top-level imports must remain library-independent; avoid requiring optional/heavy deps at import time.  
2. **Optional Dependency Guarding** — Non-core libs must be wrapped in `is_*_available()` or equivalent checks, with clear install guidance.  
3. **Consolidated Dependency Flags** — Related deps should be grouped under a single consolidated flag (e.g., `is_music_available`).  
4. **Dummy / Fallback Exports** — Provide dummy/stub objects when deps are missing so API shape stays stable.  
5. **Feature Extractor I/O Contract** — Clearly specify single vs. batch inputs; handle padding/unpadding for GPU compatibility.  
6. **Separation of Concerns** — Keep tokenization logic/constants out of feature extractors; use a dedicated tokenizer/config.  
7. **Pattern Consistency** — Follow existing project import/dependency/dummy export patterns consistently.  
8. **Batching & Efficiency** — Prefer batch-friendly APIs; if only single-item supported, warn and document.  
9. **Breaking Changes** — No public API breaks without deprecation + migration path.  
10. **Type Hints** — Public functions/classes require complete type annotations.  

