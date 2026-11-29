# Muscly Skipping Club (MSC)

Official dashboard for the MSC 50-Day Challenge · 5 November–24 December 2026.

## Website links

- 🟢 **[Official MSC dashboard](https://musclyskippingclub.github.io/)** — live website for participants.
- 🟣 **[MSC preview dashboard](https://musclyskippingclub.github.io/preview/)** — test new features before release. Publicly accessible; uses the same official live records.

## Repository structure

| Location | Purpose |
| --- | --- |
| `main/index.html` | Official homepage (GitHub Pages publishes `main` from the root). |
| `main/preview/index.html` | Published preview with a yellow development banner. |
| [`enhancement/consistency-and-personal-progress`](https://github.com/musclyskippingclub/musclyskippingclub.github.io/tree/enhancement/consistency-and-personal-progress) | Development branch for consistency and participant progress enhancements. |

## Release workflow

Develop and test changes on a separate branch, publish a preview for review, and update the official homepage only after approval.

The dashboard reads the official MSC data feed. Previewing the website does not change participant records; the reporting form, if open, remains the official submission form.

**One rope. One community. One goal: consistency.**
