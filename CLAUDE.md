# CLAUDE.md — AI Assistant Guide for awesome-chatgpt-prompts

This file provides context for AI assistants (Claude, Copilot, Cursor, etc.) working in this repository.

---

## Project Overview

**awesome-chatgpt-prompts** is a curated collection of AI prompts for ChatGPT, Claude, Gemini, Copilot, Grok, Llama, Mistral, and other models. It powers the website at [prompts.chat](https://prompts.chat).

- **License**: CC0 1.0 Universal (public domain)
- **Maintainer**: [@f](https://github.com/f) (Fatih Kadir Akın)
- **Stack**: Jekyll (static site) + Vanilla JS + GitHub Pages
- **Data format**: CSV (the source of truth for all prompts)

---

## Repository Structure

```
.
├── prompts.csv              # Primary prompts database (220+ entries)
├── vibeprompts.csv          # "Vibe" / coding-focused prompts (36 entries)
├── README.md                # Human-readable list of all prompts (source of truth for web rendering)
├── CONTRIBUTING.md          # Contribution guidelines
├── _config.yml              # Jekyll site configuration
├── _layouts/                # Jekyll HTML templates
│   ├── default.html         # Main site layout (Tailwind CSS, dark mode, platform pills)
│   ├── embed.html           # Embeddable widget layout
│   └── embed-preview.html   # Embed preview layout
├── script.js                # Main frontend JS (search, filter, variable system, platform selector)
├── style.css                # Main stylesheet
├── embed-script.js          # Embeddable widget JS
├── embed-style.css          # Widget styles
├── embed-preview-script.js  # Preview widget JS
├── embed-preview-style.css  # Preview widget styles
├── scripts/
│   └── find-prompt          # CLI fuzzy-search tool (Bash + Ruby + fzf)
├── sponsors/                # Sponsor page (index.md, prompts.json, script.js)
├── vibe/                    # Vibe prompts sub-section (index.md, script.js)
├── Gemfile                  # Ruby/Jekyll dependencies
└── .github/
    ├── workflows/
    │   ├── publish.yml       # Build & deploy to GitHub Pages on push to main
    │   ├── ai_bot.yml        # AI-powered PR automation (/ai commands, GPT-3.5-turbo)
    │   ├── auto_commands.yml # Auto-triggers /ai commands on PR open/reopen
    │   └── csv_linter.yml    # Validates CSV structure on every PR
    ├── FUNDING.yml
    └── pull_request_template.md
```

---

## Data Files (Source of Truth)

### `prompts.csv`

The canonical database of prompts. **Always keep this in sync with README.md.**

| Column    | Description                                      |
|-----------|--------------------------------------------------|
| `act`     | Short title, no "Act as" prefix (e.g. `Linux Terminal`) |
| `prompt`  | Full prompt text, single line, no leading/trailing whitespace |
| `for_devs`| `TRUE` or `FALSE` — marks developer-specific prompts |

**CSV Rules (enforced by `csv_linter.yml`):**
- Header must be exactly: `act,prompt,for_devs`
- Every row must have exactly 3 non-empty columns
- No trailing whitespace in any field
- File must be UTF-8 (no BOM) with Unix line endings (LF, not CRLF)
- Fields containing commas or double-quotes must be properly quoted/escaped per RFC 4180

### `vibeprompts.csv`

Same 3-column structure as `prompts.csv`. Used exclusively for the `/vibe` section.

### `README.md`

Contains all prompts in Markdown format. Each entry follows this exact pattern:

```markdown
## Act as a [Prompt Title]

Contributed by: [@username](https://github.com/username)

> Prompt text goes here, formatted as a blockquote.
> Can span multiple lines within the blockquote.
```

**The `README.md` and `prompts.csv` must always be kept in sync.** When adding a new prompt, update both files.

---

## Adding a New Prompt

Follow these steps precisely (see also `CONTRIBUTING.md`):

1. **Test the prompt** thoroughly before submitting.
2. **Update `README.md`**:
   - Add a new `## Act as a [Title]` section.
   - Include a `Contributed by:` line with a GitHub profile link.
   - Write the prompt as a Markdown blockquote (`> ...`).
3. **Update `prompts.csv`**:
   - `act` field: title without the "Act as" or "Act as a" prefix.
   - `prompt` field: single-line version of the prompt (collapse newlines).
   - `for_devs` field: `TRUE` if developer-focused, `FALSE` otherwise.
   - Properly escape any double-quotes within fields by doubling them (`""`).
4. Open a PR — the `csv_linter.yml` workflow will validate your CSV automatically.

---

## Development Workflows

### Local Development (Jekyll)

```bash
# Install dependencies
bundle install

# Serve locally with live reload
bundle exec jekyll serve

# Build for production
bundle exec jekyll build
```

The site is served from `_site/` (git-ignored). The `_config.yml` sets the site URL to `https://prompts.chat`.

### GitHub Actions Workflows

| Workflow | Trigger | Purpose |
|---|---|---|
| `publish.yml` | Push to `main` | Build Jekyll site and deploy to GitHub Pages |
| `csv_linter.yml` | PR opened/updated | Validate `prompts.csv` and `vibeprompts.csv` structure |
| `auto_commands.yml` | PR opened/reopened/synchronized | Auto-post `/ai resolve` if conflicts exist; auto-post `/ai suggest title` if PR title starts with "updated" |
| `ai_bot.yml` | Issue/PR comment with `/ai` prefix | AI-powered automation (owner-only) — see below |

### AI Bot Commands (`ai_bot.yml`)

Only the repository owner (`@f`) can trigger these via issue/PR comments:

- `/ai resolve` — Extracts prompt changes from the PR diff, normalizes formatting, creates a new clean branch and PR superseding the original.
- `/ai suggest title` or `/ai rename` — Uses GPT-3.5-turbo to generate a conventional commit-style PR title.
- `/ai <custom instruction>` — General-purpose AI assistance that can create branches/PRs with suggested changes.

---

## Frontend Architecture

### `script.js` — Main Frontend

Key features implemented in vanilla JavaScript:

- **Dark mode**: Toggled via a button, persisted in `localStorage`.
- **Variable system**: Prompts support `${varName:defaultValue}` and `{{varName}}` syntax. The UI detects these and renders inline input fields.
- **Platform selector**: Pills for ChatGPT, Claude, Copilot, Grok, Perplexity, Mistral, Gemini, Llama — controls the "Use this prompt" link target.
- **Language selector**: Supports 12+ languages; appends a language instruction to the prompt.
- **Tone selector**: Adjusts the tone of prompts (professional, casual, creative, etc.).
- **Audience filter**: Toggles between "everyone" and "developers" views (using `for_devs` column).
- **Search**: Real-time full-text search across prompt titles and content.
- **GitHub stars**: Fetched live from the GitHub API and displayed in the header.
- **Chrome extension integration**: Detects the extension and shows relevant UI.

### `_layouts/default.html`

The primary Jekyll layout. Uses **Tailwind CSS** (CDN). Contains:
- Responsive header with platform pills and dark mode toggle
- Sidebar with search and filter controls
- Main content area rendered from `README.md`
- Footer with sponsor/e-book links
- Google Analytics (`G-MSNHFWTE77`)

### Embedding System

Three sets of files support embeddable widgets on external sites:
- `embed.html` + `embed-script.js` + `embed-style.css`
- `embed-preview.html` + `embed-preview-script.js` + `embed-preview-style.css`

---

## Conventions & Rules

### Prompt Formatting

- Titles use title case: `Act as a Linux Terminal` (not `act as a linux terminal`)
- Remove "Act as" / "Act as a" prefix in CSV `act` column
- Prompt text in README is a blockquote (`>`)
- Prompt text in CSV is a single line (no literal newlines inside the field)
- Do not add trailing spaces or punctuation at the end of titles

### Git & PR Conventions

- PRs must be submitted from a fork
- PR titles should be descriptive (not just "updated" — the bot will auto-trigger a rename)
- The CSV linter runs automatically; fix any reported issues before requesting review
- The main branch is `main` (not `master`); `master` is a legacy local branch

### Code Style

- JavaScript: vanilla ES6+, no frameworks, no bundler
- CSS: Tailwind utility classes in HTML; custom rules in `style.css`
- Jekyll: standard Liquid templating; no custom plugins
- Shell scripts: Bash with Ruby one-liners for CSV processing

---

## CLI Tool

```bash
# Interactive fuzzy search (requires fzf, ruby, curl)
./scripts/find-prompt "linux"

# Or pipe directly from the main branch CSV
curl -s https://raw.githubusercontent.com/f/awesome-chatgpt-prompts/main/prompts.csv | \
  tail +2 | ruby -rcsv -e 'CSV.parse(STDIN.read){|r| puts r.join("\t")}' | \
  fzf --preview 'echo {2} | fold -s -w $(tput cols)' | cut -f2
```

---

## Key Constraints for AI Assistants

1. **Never modify `prompts.csv` headers** — must remain `act,prompt,for_devs` exactly.
2. **Keep README and CSV in sync** — every prompt in one must appear in the other.
3. **Single-line prompts in CSV** — no embedded newlines; collapse to a single line.
4. **CC0 license** — all contributed content must be compatible with public domain dedication.
5. **No frameworks** — the frontend uses vanilla JS and Tailwind CDN only; do not introduce npm packages or bundlers.
6. **Jekyll only** — do not add non-standard Jekyll plugins (GitHub Pages has a restricted plugin allowlist).
7. **The AI bot (`ai_bot.yml`) uses `OPENAI_API_KEY`** — it calls OpenAI's API, not Anthropic's. Do not change this without updating the secret references.
