# intuitive
## Intuitive is a slick CSS Framework

### 1. Better, Simpler Grid 

Most grid systems today use one of two layout methods: float or inline-block. But neither of these methods were really intended to be used for layout and as a result have pretty significant problems and limitations.

_Flexbox not only eliminates these problems, it opens up an entirely new world of possibilities._

### 1.1. Features of a Flexbox Grid System

Grid systems usually come with a myriad of sizing options, but the vast majority of the time you just want two or three elements side-by-side. Given this, why should we be required to put sizing classes on every single cell?

Listed below are some of my criteria for an ideal grid system. Fortunately, with Flexbox we get most of these features for free.

By default, each grid cell is the same width and height as every other cell in the row. Basically they all size to fit by default.

For finer control, you can add sizing classes to individual cells. Without these classes, the cells simply divide up the available space as usual.

For responsive grids, you can add media query-specific classes to the cells.
Individual cells can be aligned vertically to the top, bottom, or middle.
When you want all of the cells in a grid to have the same sizing, media, or alignment values, you should be able to just add a single class to the container to avoid unnecessary repetition.

Grids can be nested as many levels deep as needed.

### 1.2. Basic Grids

The grid cells below do not specify any widths, they just naturally space themselves equally and expand to fit the entire row. They’re also equal height by default.
