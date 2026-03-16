# imgdassign6
https://editor.p5js.org/jjjjavad/sketches/j6iu-Whm9

For this assignment, I implemented the classic Game of Life algorithm, utilizing 2D arrays to track the current and next generations of the grid.

Rather than keeping the cells as strict binary integers , I manipulated the array data to track integer aging. 

When a cell is born, its value is set to 1. For every generation it survives, its value increments, shifting its color gradient dynamically from bright green to deep cyan.
When a cell dies due to over/under-population, instead of snapping to 0, its value drops to -1. Dead cells decrement further into negative numbers each frame, translating visually into a
fading red "heat signature" that decays into the background. This creates a ghosting effect that maps the life line of the cells.
