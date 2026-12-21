*21 December 2026*

# Hadwiger-Nelson tiling viewer

Erik deNeve

Recent work on the Hadwiger–Nelson problem has produced periodic tilings in which six colors cover more than 99.99% of the plane. No two points of the same color lie exactly one unit apart.

The viewer compares seven tilings. Red marks regions filled by a seventh color. White marks gaps left uncolored.

**[Open the interactive viewer](https://numbersandcode.github.io/Hadwiger-Nelson-tiling-viewer/Beta_TilingViewer_v1.16.html)** · [Mathematical guide](Beta_TilingViewer_v1.16.md)

<p align="center">
  <img src="sparse-seventh.png" width="49%" alt="A magnified view of Sparse Seventh, with a narrow red sliver between curved tile edges.">
  <img src="isbell-hexagons.png" width="49%" alt="Five rows of regular hexagons in John Isbell’s tiling, with a red hexagon at the center.">
</p>

**Sparse Seventh** (left) is shown at high magnification. Across the full tiling, red occupies about one part in 14,331. In **John Isbell’s regular hexagonal tiling** (right), each color occupies exactly one seventh of the plane.

In **Levy Ezra’s PC6 tiling**, the white gaps contain two points exactly one unit apart. If the six original color classes remain unchanged, completing this tiling requires at least eight colors in total.

## Viewer controls

- **Compare all** lists the seven tilings and their area fractions. Selecting a name opens the corresponding tiling.
- **Base gap** (`R`) centers the largest region left by the first six colors. **Field** (`0`) restores the wider view.
- **Unit circle** (`U`) shows the points one unit from the center.

## License and attribution

The original work in this repository is released under the [MIT License](LICENSE).

The [PC6 source data](https://github.com/levvy0g/hadwiger-nelson-17002/blob/0ede9e67f1b72971b0cdca69b82f0cae9e0c9bed/data/coloring.json) (© 2026 Levy Ezra) are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The viewer merges adjacent pieces of each tile and uses a different palette. The PC6∗ variant adjusts the spacing between bands and replaces parts of the boundaries with circular arcs.
