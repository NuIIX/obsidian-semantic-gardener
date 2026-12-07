# GitHub Copilot Code Review Instructions (Semantic Gardener)

Review Pull Requests for Obsidian plugin safety, privacy, TypeScript strictness, and Svelte 5 hygiene:

1. **Vault Safety & Privacy:**
   - Protect user Markdown notes from unintended data loss: ensure refactoring/merge operations preserve human-in-the-loop confirmation, undo/rollback guarantees, and never send vault contents externally outside explicit BYOK Gemini calls.
   - Reject hardcoded API keys or unsafe eval/HTML injection (innerHTML) on note content.
2. **TypeScript, Svelte 5 & Worker Performance:**
   - Enforce strict TypeScript types (avoid ny), proper error handling on Web Worker / ONNX / Gemini API failures, and clean lifecycle cleanup (onDestroy / $effect teardown).
3. **Testing:**
   - Require unit tests in 	est/ for clustering, similarity thresholds, diffing, and Markdown AST transformations.