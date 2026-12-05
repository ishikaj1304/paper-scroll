# paper / scroll
A mobile-first doomscroll feed for human–AI interaction research published in 2024–2026. Starts with 15 source-checked briefs (CHI, CHI EA, CSCW, IUI). Each includes a DOI, all authors, paraphrased summary, aim, obstacle, methods, findings/contribution and a clearly distinguished future research suggestion.

## Run immediately
Open `index.html` in a desktop browser. The embedded starter catalog works without any API keys or backend. For full PWA functionality, serve the folder (`python -m http.server 8000`) and open `http://localhost:8000`. The site uses `papers.json` when available. Browser local storage remembers saved, read and delivered papers. The feed prioritizes papers not yet delivered, four per batch. After exhausting the selected library, use Start new cycle or change filters. A refresh is a new selection from the available pool, not a guarantee of a newly published paper. Search accesses the whole library, including previously shown papers.

## Deploy on GitHub Pages
1. Create a new public repository named `paperscroll` at https://github.com/new. Use `main` as default branch.
2. Upload the **contents** of this folder, including the hidden `.github` directory. Easiest: clone the new repo and copy these files, then `git add . && git commit -m "Launch PaperScroll" && git push -u origin main`. GitHub's web upload may omit hidden directories; add `.github/workflows/pages.yml` manually if needed.
3. Go to Settings → Pages → Build and deployment → Source → GitHub Actions.
4. Open Actions → Publish PaperScroll → Run workflow. When deployment completes, Settings → Pages shows the site address (typically `https://YOUR-USERNAME.github.io/paperscroll/`).
5. Open that address on your phone. On iOS Safari: Share → Add to Home Screen; on Android Chrome: menu → Add to Home screen / Install app. Offline reading uses the cached catalog; internet is needed for paper links and updates.

## Grow the library automatically
The included GitHub workflow runs Monday, Wednesday and Friday (UTC), and on manual dispatch. Pushes deploy without querying paid APIs. To enable new paper discovery, go to Settings → Secrets and variables → Actions → New repository secret, and add:
- `OPENALEX_API_KEY` from https://openalex.org/settings/api (see https://help.openalex.org/quickstart/)
- `OPENAI_API_KEY` from https://platform.openai.com/api-keys (API usage billed separately from ChatGPT)

Optionally set Actions variable `OPENAI_MODEL` (default `gpt-4.1-mini`); change `MAX_NEW` in workflow to control the number of generated briefs (default 30 per update, up to 90 candidate classifications). The job searches OpenAlex for a variety of HAI themes, filters dates/types, uses an LLM relevance check and abstract-grounded brief, deduplicates by DOI and normalized title, then commits the updated catalog and deploys it. API keys stay on GitHub runners, not in site code. No keys = starter library only. A failed search leaves existing data intact. Rate limits, billing, API indexing and abstract availability affect results. Automated briefs are explicitly labeled and may omit details unavailable from the abstract. Verify important findings in original papers. Not an exhaustive literature review. Duplicate preprint/final versions with different titles may remain.

## Files
- `index.html` mobile app, embedded starter library; no build step.
- `papers.json` mutable paper library, with provenance links.
- `scripts/update_catalog.py` automated search and abstract summarization.
- `.github/workflows/pages.yml` deploy + refresh.
- `manifest.webmanifest`, `sw.js`, `icon*.png` installable/offline PWA assets.
- `scripts/make_seed.py` regenerates the original 15 entries; **do not run after growing the catalog unless you intend to reset it**.

The initial source links are recorded with each brief. Suggested future research is a starting point for reading and brainstorming, not a claim of novelty or an author statement unless marked as such.
