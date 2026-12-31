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

## Publish

GitHub Pages serves the root folder of `main` at <https://moatlesslabs.com>, so
merging a pull request publishes it. `CNAME` holds the domain, and `.nojekyll`
tells GitHub to serve the files as they are.

## Font

[Overpass](https://github.com/RedHatOfficial/Overpass) is bundled under the
[SIL Open Font License](fonts/overpass-OFL.txt), so that the site makes no
outside requests. Only the Latin characters are included.
