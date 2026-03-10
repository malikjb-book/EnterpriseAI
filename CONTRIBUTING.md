# Contributing to Enterprise AI

Thank you for your interest in contributing to this book! Here's how you can help.

## 📋 How to Contribute

### Reporting Issues
- Use [GitHub Issues](../../issues) to report typos, factual errors, or missing content.
- Tag issues with appropriate labels: `typo`, `content-error`, `enhancement`, `question`.

### Suggesting Edits
1. Fork this repository.
2. Create a feature branch: `git checkout -b fix/chapter-05-typo`
3. Make your changes following the style guide below.
4. Submit a Pull Request with a clear description of the change.

### Proposing New Content
- Open a GitHub Issue describing the proposed content.
- Include: chapter/section it applies to, summary of the addition, and any references.

---

## ✍️ Style Guide

### Formatting
- Use **Markdown** for all chapter content.
- Wrap lines at a reasonable length for readability.
- Use ATX-style headers (`#`, `##`, `###`).
- Use fenced code blocks with language identifiers for all code examples.

### Naming Conventions
- Chapter directories: `NN-slug-name/` (e.g., `05-intelligent-document-processing/`)
- Chapter files: `chapter.md`
- Figures: Place in `figures/` subdirectory within the chapter.
- Figure naming: `fig-NN-description.png` (e.g., `fig-01-idp-pipeline.png`)

### Code Samples
- All runnable code goes in `code-samples/chNN-slug/`.
- Include a `README.md` in each code sample directory with setup instructions.
- Use Python 3.10+ unless the chapter specifies otherwise.

### Citations & References
- Cite sources inline using numbered references: `[1]`, `[2]`.
- Add full references to `chapters/appendices/appendix-c-references.md`.

---

## 🔍 Review Process

1. All changes go through Pull Request review.
2. At least one review is required before merging.
3. Reviewers check for: accuracy, clarity, consistency, and adherence to the style guide.

---

## 📜 License

By contributing, you agree that your contributions will be licensed under the same [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) license as the rest of this work.
