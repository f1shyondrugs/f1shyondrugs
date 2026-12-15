# Profile configuration

This profile for `f1shyondrugs` is generated with Expressive Profile.

Edit `profile.json` to change the text, stack groups, links and project cards. `projects.cards` supports `id`, `title`, `url`, `text`, optional `icon`, `tags` and `repoUrl`. Use `repoUrl` only for a public repository; its current stars are reused when available. A project without public repository metadata shows no invented star count. LOTB is deliberately labelled as in development.

The bundled `.profile/render.mjs` preserves custom project names and destinations during scheduled refreshes. `.profile/version-assets.mjs` gives social SVGs and stack cards content-based filenames so cached images cannot show earlier content after changes. The Java coffee-cup glyph in `icons.json` comes from [Devicon](https://github.com/devicons/devicon/blob/master/icons/java/java-plain.svg), normalized from its 128-unit viewBox to the renderer's 24-unit brand-icon coordinates. The workflow runs hourly using the profile repository's normal GitHub token. No personal access token is included or required. The stack was curated from language metadata and selected manifests; private audits and private repository names are not included.

The visual renderer comes from [metawka/expressive-profile](https://github.com/metawka/expressive-profile), upstream revision `0dacdd6b4cd8d649b71ace733afbfe1b92649955`. The custom-card source patch is in `custom-projects.patch`; upstream and font licenses are in `licenses/`. The original site's editor does not support these extra card fields, so keep this configuration and bundled renderer when editing the profile.

The Refresh profile workflow can also be run manually from the repository's Actions tab. It refreshes public GitHub metadata while retaining the curated stack and custom project cards.

## Icons and calendar contrast

`icons.json` also carries GitHub Octicons (`brand:oct-*`, MIT, from `@primer/octicons`) and grayscale project logos under `img` (`img:metis`, `img:lotb`, `img:pointer`, `img:portfolio`, `img:autocaptions`; the After Effects tile is a stylised stand-in, not Adobe artwork). The bundled renderer draws `img:` icons clipped to a rounded tile and tints transparent logos with the theme colour. Calendar day numbers pick black/white-ish text by contrast ratio (at least 4.5:1) so they stay readable in the monochrome scheme.
