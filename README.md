# teardown

Interactive exploded-view sections for the project pages on humanature.design.

Each `.js` file is one self-contained section. GitHub Pages serves them, and a page shows one with a Code block like this:

```html
<div data-teardown="chess-set" data-slider="off"></div>
<script src="https://seantabris.github.io/teardown/chess-set.js" defer></script>
```

| Project | File | `data-teardown` |
| --- | --- | --- |
| Chess Set | `chess-set.js` | `chess-set` |
| Suiseki Lamp | `suiseki-lamp.js` | `suiseki-lamp` |
| Halo Cane | `halo-cane.js` | `halo-cane` |
| Mokume Pulls | `mokume-pulls.js` | `mokume-pulls` |

- Remove `data-slider="off"` to show the slider under the drawing.
- The files are generated, not written by hand. To change a section, rebuild it and replace its file here under the same name. The site picks the change up a few minutes after it is pushed; nothing on the page itself needs editing.
