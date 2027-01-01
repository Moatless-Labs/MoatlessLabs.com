# MoatlessLabs.com

The portfolio website for [Moatless Labs](https://github.com/Moatless-Labs).

It is one static page, `index.html`, with its styles in `styles.css`. There is
no build step, and nothing to install.

## Preview

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server
```

## Add a project

Copy one of the `<article class="project">` blocks in `index.html` and change
its picture, text, and links.

Pictures are inline SVG in white and grey lines on black, with one colour,
`#3333ff`. The classes `wall`, `line`, `trail`, and `blue` set the strokes and fills.

## Hero

The dungeon map, the lettering, and the moat are inline SVG at the top of
`index.html`. There are two drawings: `.wide`, and `.tall` for phones. The
opening is all CSS, in the `prefers-reduced-motion: no-preference` block of
`styles.css`. Without motion, the page shows its finished state straight away.

## Rooms

Each section is a `.room` on the same map, joined by a `.passage`. The hatching
around the walls is `images/hatch.svg`, used as a border image.

## Publish

GitHub Pages serves the root folder of `main` at <https://moatlesslabs.com>, so
merging a pull request publishes it. `CNAME` holds the domain, and `.nojekyll`
tells GitHub to serve the files as they are.

## Fonts

[Overpass](https://github.com/RedHatOfficial/Overpass) is bundled under the
[SIL Open Font License](fonts/overpass-OFL.txt), so that loading it
makes no outside request. Only the Latin characters are included.

The lettering is included as outlines, not as font files. Both fonts are also
under the SIL Open Font License:

- The hero lettering and room numbers are drawn from
  [Manufacturing Consent](https://github.com/googlefonts/manufacturing-consent-font),
  with the strokes of the name thinned.
- The section titles, and the name in the top bar and footer, are drawn from
  [Germania One](https://fonts.google.com/specimen/Germania+One).
