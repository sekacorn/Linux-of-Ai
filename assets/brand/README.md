# Linux of AI brand assets

<p>
  <img src="mark.svg" alt="Linux of AI mark" width="64">
</p>

## The mark

A rounded frame, the boundary a vendor draws around a system, left open on one
side. Inside it is a small graph: what you define in your own repository. One edge
leaves through the opening and ends in a green node: the system can move out,
and that move can be shown.

## Files

| File | Use |
|---|---|
| [`mark.svg`](mark.svg) | The mark alone: avatars, favicons, small spaces. Works on light and dark backgrounds. |
| [`logo-light.svg`](logo-light.svg) | Mark and wordmark for light backgrounds. |
| [`logo-dark.svg`](logo-dark.svg) | Mark and wordmark for dark backgrounds. |
| [`social-preview.png`](social-preview.png) | 1280 x 640 image for the GitHub social preview and link cards. |
| [`social-preview.html`](social-preview.html) | Source of the social preview. Regenerate with a headless browser (the command is in the file). |

The wordmark is drawn as monoline paths, not set in a font, so it renders the same
everywhere. In a README, show the right logo for the reader's theme:

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/brand/logo-dark.svg">
  <img src="assets/brand/logo-light.svg" alt="Linux of AI" width="360">
</picture>
```

The social preview is not applied automatically: a repository admin uploads
`social-preview.png` under **Settings → General → Social preview**.

## Colors

| Role | Light background | Dark background |
|---|---|---|
| Frame gradient | `#3B6FE0` → `#6E9BF5` | same |
| Graph | `#4F7EEA` | `#7AA7F7` |
| Exit node | `#22C55E` | same |
| "Linux" | `#0F172A` | `#F1F5F9` |
| "of" | `#64748B` | `#94A3B8` |
| "AI" | `#3B6FE0` | `#7AA7F7` |
| Card background | | `#0B0F17` |

## Use

- Keep the mark's proportions and colors; don't add effects or outlines.
- Leave clear space around the logo of at least the height of the exit node.
- Don't combine the mark with a penguin or any other Linux kernel or Linux
  Foundation imagery. Linux of AI is an independent project and is not affiliated
  with, endorsed by, or sponsored by the Linux Foundation.
- Don't use the logo in a way that suggests a certification, an endorsement or a
  compliance status.

The assets are licensed under Apache-2.0 with the rest of this repository.
