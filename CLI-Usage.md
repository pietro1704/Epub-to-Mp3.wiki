# CLI Usage

Always activate the venv before running CLI commands (required for Piper fallback):

```bash
source .venv/bin/activate
```

## Basic Conversion

```bash
python -m python_app.main convert book.epub
python -m python_app.main convert book.pdf
```

Output MP3s are saved to `output/Book_Title/`.

## Engine Selection

```bash
python -m python_app.main convert book.epub --engine edge    # Edge-TTS (default)
python -m python_app.main convert book.epub --engine kokoro  # Kokoro (EN/JA/ZH only)
python -m python_app.main convert book.epub --engine piper   # Piper (offline, all languages)
```

## Chapter Selection

```bash
# Single chapter
python -m python_app.main convert book.epub --chapter 3

# Multiple chapters
python -m python_app.main convert book.epub --chapter 5.1,5.2,5.3

# Selecting a parent chapter converts all subsections (3.0, 3.1, 3.2, ...)
python -m python_app.main convert book.epub --chapter 3
```

## Inspection & Cache

```bash
# Preview chapter structure (saves parsed text to .cache/)
python -m python_app.main convert book.epub --show-structure

# Force re-parse (ignore existing cache)
python -m python_app.main convert book.epub --clear-cache
```

## Batch Conversion

```bash
# Multiple files
python -m python_app.main convert book1.epub book2.pdf

# Entire folder
python -m python_app.main convert --batch ~/audiobooks/
```

## Other Options

```bash
# Interactive menu (pick engine, voice, settings)
python -m python_app.main convert book.epub --menu

# Disable parallel chapter conversion
python -m python_app.main convert book.epub --no-parallel

# Verbose output
python -m python_app.main convert book.epub --verbose
```

## Shell Autocomplete

```bash
# Zsh — add to ~/.zshrc
echo "source $(pwd)/shell-completion.zsh" >> ~/.zshrc && source ~/.zshrc
```

Tab-completes `.epub`/`.pdf` paths and `--engine` values.

## Oversized Chapter Handling

Some EPUBs (e.g. Companhia das Letras) pack entire books into a single chapter.
The converter auto-warns when a chapter is >5× the median size.

```bash
MAX_CHAPTER_CHARS=50000 python -m python_app.main convert book.epub
```

Chapters larger than `MAX_CHAPTER_CHARS` are skipped (0 = disabled).
