 Copilot Pull Request Review Instructions

You are reviewing a Pull Request. 
Evaluate the PR **rule-by-rule**, but also **go beyond the minimum**:
- If a rule is satisfied, still scan the diff for **any minor issues, edge cases, or style nits** related to that rule and add comments if possible.



## Rules
1. **Top-level Imports Independence** — Top-level `__init__` imports/exports must remain dependency-neutral—no optional/heavy deps at import time; only dependency-free symbols may be added unconditionally to _import_structure, while dependency-bound classes (e.g., FeatureExtractor) must be gated with availability checks and dummy fallbacks.   
2. **Optional Dependency Guarding** — Non-core libs must be wrapped in `is_*_available()` or equivalent checks, with clear install guidance.  
