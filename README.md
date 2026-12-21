# AI Water Telemetry

A cosmic-black, Fira Code SVG for your GitHub profile. The card combines a 28-day public push chart and repo count with an optional, manually supplied AI token baseline. The water number is a what-if calculation, not measured consumption.

## Put it on your profile

1. Open or create your **public** profile repository: `YOUR-USERNAME/YOUR-USERNAME`. Its README must be at the repository root.
2. Copy `render-water-stats.py`, `tokens.json`, and `.github/workflows/water-stats.yml` into that repo on its default branch. Preserve the paths, including the hidden `.github` folder. Keep your own README; do not copy this guide over it.
3. In the profile repository, open **Actions → Rebuild AI water card → Run workflow** on the default branch. Enable Actions for that repo first if prompted. The workflow uses GitHub’s built-in token, so no API secret is needed. Once the run is green, confirm `water-stats.svg` exists. If pushing the SVG is blocked by branch protection, review the workflow permissions and branch rules; don’t disable organization protections.
4. Add this line to your existing profile README:

   ```md
   ![AI Water Telemetry](./water-stats.svg)
   ```

## Set your token baseline

In your **profile repository**, open `tokens.json` and change `lifetime_tokens` from `0` to a whole number, for example `1000000`. Use digits only: no commas or quotation marks. Use `0` if you do not want to supply an estimate.

Commit the edit to the default branch. It triggers **Rebuild AI water card**; check the Actions run before looking at the SVG. The number is public in a public profile repository. Do not paste prompts, account exports, or API keys into this file.

## What updates

| Signal | Source |
| --- | --- |
| GitHub activity | Observed public push events, not individual commits, over 28 Manila calendar days. Excludes the profile repo, the repo running this workflow, and bot actors. |
| Public repositories | GitHub’s public profile count. |
| Token baseline | Manual estimate in `tokens.json`; the starter begins at zero. Browser chats, private repos, and prompts are not collected. |
| Water scenario | Entered tokens ÷ 1,000 assumed tokens per prompt × 0.26 mL per prompt. Uses the [Gemini Apps May 2025 median text-prompt benchmark](https://arxiv.org/abs/2508.15734), not a universal conversion or a personal measurement. |

The workflow runs around midnight Manila time, on relevant default-branch edits, or on demand. The date on the card applies to GitHub data only. GitHub’s feed can lag and is capped at 300 events; if the cap falls inside the 28-day window, the push count is a lower bound. A failed run leaves the last published card available. Check **Actions** and the date on the card if updates appear stale. GitHub’s image cache can briefly serve an older SVG.

The starter code is MIT-licensed. [Fira Code](https://github.com/tonsky/FiraCode/blob/master/LICENSE) is separately licensed under SIL OFL 1.1; its font files are not bundled.
