# Graphing 3D Wiki

## Description
Graph 3D plotter inspired by Desmos 2D graphing calculator. Program can plot any function with two parameters, surface areas or 3D predicates.

## Week 1
This week:
- Created template for main file;
- Created Makefile;
- Implemented support classes: utility::Vector (3D vector);
- Implemented camera that moves on pressed keys 'A', 'W', 'S', 'D', zooms in on pressed key 'Z' and zooms out on pressed key 'X'. Camera movement is implemented using sphere parameterization:
    * <a href="https://www.codecogs.com/eqnedit.php?latex=x&space;=&space;cos(\alpha)\cdot&space;cos(\beta)\cdot&space;r," target="_blank"><img src="https://latex.codecogs.com/gif.latex?x&space;=&space;cos(\alpha)\cdot&space;cos(\beta)\cdot&space;r" title="x = cos(\alpha)\cdot cos(\beta)\cdot r," /></a>
    * <a href="https://www.codecogs.com/eqnedit.php?latex=z&space;=&space;cos(\alpha&space;)\cdot&space;sin(\beta&space;)\cdot&space;r" target="_blank"><img src="https://latex.codecogs.com/gif.latex?z&space;=&space;cos(\alpha&space;)\cdot&space;sin(\beta&space;)\cdot&space;r" title="z = cos(\alpha )\cdot sin(\beta )\cdot r" /></a>
    * <a href="https://www.codecogs.com/eqnedit.php?latex=y&space;=&space;sin(\alpha)\cdot&space;r" target="_blank"><img src="https://latex.codecogs.com/gif.latex?y&space;=&space;sin(\alpha)\cdot&space;r" title="y = sin(\alpha)\cdot r" /></a>

- Created colors header file with list of macro colors.
- Implemented axis and grid draw functions.

![week1](https://raw.githubusercontent.com/MATF-RG19/RG43-crtanje-trodimenzionalnih-grafika/master/weeks/week1.gif)

Next week:
- Reorganized and refactored files;
- Implement simple function plotter.

## Week 2
This week:
- Implemented simple function plotter that plots function grid:
    * Function grid is plotted using consecutive lines (GL_LINES),
    * Points are generated using double for loop for x-coordinates and y-coordinates where z-coordinate is 
      calculated using x-coordinate and y-coordinate: <a href="https://www.codecogs.com/eqnedit.php?latex=z&space;=&space;f(x,&space;y)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?z&space;=&space;f(x,&space;y)" title="z = f(x, y)" /></a>,
    * Points are sorted by x axis (points_by_x) and by y axis (points_by_y),
    * Sorted points are divided in sets by calculating their y-coordinate position distance for lines parallel to 
      x-axis and calculating their x-coordinate position distance for lines parallel to y-axis. Two points belong 
      to the same line if and only if they have same x-coordinate or if they have same y-coordinate;
    * Only one function can be plotted.

![week2](https://github.com/MATF-RG19/RG43-crtanje-trodimenzionalnih-grafika/blob/master/weeks/week2.gif)

Next Week:
- Implement Function struct;
- Implement composite function plotter;
- Add time parameter to function plotter.

## Week 3
Delayed to week 4.

This Week:
- Implemented Composite Function plotter. Each Function class is defined by its function and plot interval range. 
- Didn't add time parameter to function plotter. 

Next Week:
- Add time parameter to function plotter.

## Week 4
This week:
- Implemented window reshaping;
- Implemented timer;
- Modified plotter to plot functions using array of lambda functions;
- Added time parameter to function plotter: 
    * <a href="https://www.codecogs.com/eqnedit.php?latex=z&space;=&space;f(x,&space;y,&space;t)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?z&space;=&space;f(x,&space;y,&space;t)" title="z = f(x, y, t)" /></a>,
    * <a href="https://www.codecogs.com/eqnedit.php?latex=t&space;\in&space;[-1,&space;1]" target="_blank"><img src="https://latex.codecogs.com/gif.latex?t&space;\in&space;[-1,&space;1]" title="t \in [-1, 1]" /></a>;
- Fixed some camera bugs.

![week3](https://github.com/MATF-RG19/RG43-crtanje-trodimenzionalnih-grafika/blob/master/weeks/week3.gif)
![week4](https://github.com/MATF-RG19/RG43-crtanje-trodimenzionalnih-grafika/blob/master/weeks/week4.gif)

Next week:
- Implement function graph triangulation.
- Add light and materials.

## Week 5
This week:
- Replaced old plotter with new plotter that is based on lesson 5. This makes function graph triangulation easier. No changes to plotter grid except color or grid;
- Grid can now be turned on/off using key 'g';
- Implemented light and materials:
    * Graph points have color based on z-coordinate value where high value has red color and low value has blue 
      color using formula: 
    <a href="https://www.codecogs.com/eqnedit.php?latex=p&space;=&space;\frac{tg(z)}{\pi&space;}&space;&plus;&space;0.5" target="_blank"><img src="https://latex.codecogs.com/gif.latex?p&space;=&space;\frac{tg(z)}{\pi&space;}&space;&plus;&space;0.5" title="p = \frac{tg(z)}{\pi } + 0.5" /></a> 
    * This formula converts R to [0, 1] 
    * red = p and blue = 1 - p;

![week5](https://github.com/MATF-RG19/RG43-crtanje-trodimenzionalnih-grafika/blob/master/weeks/week5.gif)

- Implemented new type of plotter, predicate plotter:
    * <a href="https://www.codecogs.com/eqnedit.php?latex=pred&space;:&space;R^4&space;\rightarrow&space;[0,&space;1],&space;pred&space;=&space;pred(x,&space;y,&space;z,&space;t)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?pred&space;:&space;R^4&space;\rightarrow&space;[0,&space;1],&space;pred&space;=&space;pred(x,&space;y,&space;z,&space;t)" title="pred : R^4 \rightarrow [0, 1], pred = pred(x, y, z, t)" /></a>
    * Predicate function takes three parameters and plots small cube if result is 1 (True);
    * Uses three for loops (for x, y, and z).
- Implemented plotter swap on key 'K'.
![week5_1](https://github.com/MATF-RG19/RG43-crtanje-trodimenzionalnih-grafika/blob/master/weeks/week5_1.gif)

Next week:
- Implement parameterization plotter.

## Week 6
- Optimized code (Predicate plotter is more precise now);
- Fixed window scaling;
- Refactored main file;
- Implemented parameterization plotter:
    * <a href="https://www.codecogs.com/eqnedit.php?latex=f&space;:&space;R^3&space;\rightarrow&space;R^3,&space;f&space;=&space;f(u,&space;v,&space;t)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f&space;:&space;R^3&space;\rightarrow&space;R^3,&space;f&space;=&space;f(u,&space;v,&space;t)" title="f : R^3 \rightarrow R^3, f = f(u, v, t)" /></a>
    * Instead of calculating z-coordinate like function plotter, parameterization plotter calculates 
      points(utility::Vector) using parameterization parameters u, v and time parameter t;
- Implemented new feature: Change plotters using key 'K' (cyclic swap);
- Implemented function plot swap using key 'N'.

![week6](https://github.com/MATF-RG19/RG43-crtanje-trodimenzionalnih-grafika/blob/master/weeks/week6.gif)

Next week: 
- Implement simple user interface;
- Implement parser(maybe).

## Week 7
This week:
- Implemented user interface;
- Created 'img' folder with images for user interface;
- Implemented fullscreen feature;
- Added new functions for plotters.

![week7_1](https://github.com/MATF-RG19/RG43-crtanje-trodimenzionalnih-grafika/blob/master/weeks/week7_1.gif)
![week7_2](https://github.com/MATF-RG19/RG43-crtanje-trodimenzionalnih-grafika/blob/master/weeks/week7_2.png)

<a href="https://www.codecogs.com/eqnedit.php?latex=z&space;=&space;x" target="_blank"><img src="https://latex.codecogs.com/gif.latex?z&space;=&space;x" title="z = x" /></a>

- Added green color to function plotter color fading:
    * Red and blue color values from week 5 remain unchanged
    * <a href="https://www.codecogs.com/eqnedit.php?latex=green&space;=&space;sin(\pi&space;\cdot&space;p)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?green&space;=&space;sin(\pi&space;\cdot&space;p)" title="green = sin(\pi \cdot p)" /></a>