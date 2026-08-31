# pixel-fantasy-tiles

124 16x16 tiles for [MakeCode Arcade](https://arcade.makecode.com), sliced from
the Pixel Fantasy World demo tileset.

Once added as an extension, the tiles appear in the tilemap editor under
**Gallery → Fantasy**. Because they come from a dependency rather than the
project, they stay out of the Assets page and the My Tiles tab.

## Use as an extension

In MakeCode Arcade: **Extensions**, then paste this repository's URL.

## Colours

The tiles are quantised to the Arcade 16-colour palette with index 8 repointed
to `#fbb954` (the tileset's main sand tone). Set that in the consuming
project's `pxt.json`:

```json
"palette": ["#000000","#FFFFFF","#FF2121","#FF93C4","#FF8135","#FFF609",
            "#249CA3","#78DC52","#fbb954","#818788","#8E2EC4","#A4839F",
            "#5C406c","#E5CDC4","#91463d","#000000"]
```

Without it, every sand path renders blue.
