# Ebook Template

A minimal GitBook-style Markdown ebook template. Use it to write chapters in Markdown and produce EPUB/PDF via GitHub Actions.

## What’s included
- book.json — book metadata (title, author)
- SUMMARY.md — table of contents
- chapters/ — Markdown chapters
- .github/workflows/{CI.yml,release.yml} — build and release pipelines (GitBook + Calibre)
- .gitignore — common ignores and GitBook build outputs

## How to use
1. Update book.json with your title/author
2. Add Markdown files under chapters/
3. Update SUMMARY.md to list chapters
4. (Optional) add a cover.jpg at the repository root
5. When creating a new repo from this template, place .github/workflows and .gitignore at the repository root

## Example
This repository serves as a complete example of organizing content and CI for building the book.
- Releases (EPUB/PDF): https://github.com/gengjiawen/buffett-chinese/releases
- Source: https://github.com/gengjiawen/buffet-chinese
