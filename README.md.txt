# Articulus – C++ Software Engineer Assignment

## Project Overview

This project implements two computer graphics problems using C++, OpenGL and GLUT.

1. Circle Rasterization
2. Best-Fit Circle using Least Squares

## Development Environment

- Language: C++
- IDE: Microsoft Visual Studio 2022
- Graphics: OpenGL
- Window and input handling: GLUT
- Operating System: Windows

## Problem 1: Circle Rasterization

The application displays a 20 × 20 grid containing 400 gray points.

The user can draw a circle by holding the left mouse button and dragging.

Features:
- Mouse-based circle drawing.
- Dynamic circle preview.
- Blue highlighting of grid points near the circumference.
- Thick blue original circle.
- Thin red inner and outer circles.
- Starting a new circle resets the previous result.

The radius is calculated using the Euclidean distance between the mouse-down position and current mouse position.

## Problem 2: Best-Fit Circle

The application allows users to select grid points and calculate a circle that best fits those points.

Features:
- Click grid points to select or deselect them.
- Selected points are displayed in blue.
- Press G to calculate the best-fit circle.
- Press C to clear selected points and the fitted circle.

### Algorithm

The implementation uses algebraic least-squares circle fitting.

The general equation is:

(x - a)² + (y - b)² = r²

Expanding:

x² + y² + Ax + By + C = 0

The implementation constructs a 3 × 3 normal-equation system and solves it using Gaussian elimination with partial pivoting.

The circle parameters are recovered using:

a = -A / 2

b = -B / 2

r = sqrt((A² + B²) / 4 - C)

The fitted circle is displayed using the existing circle drawing function.

## Controls

| Key / Action | Function |
|---|---|
| 1 | Switch to Circle Rasterization |
| 2 | Switch to Best-Fit Circle |
| Left mouse drag | Draw a circle in Problem 1 |
| Left mouse click | Select or deselect a point in Problem 2 |
| G | Generate best-fit circle |
| C | Clear Problem 2 |
| ESC | Exit application |

## Build Instructions

1. Open Assignment.sln in Visual Studio.
2. Select the appropriate build configuration.
3. Build the solution using Ctrl + Shift + B.
4. Run using Ctrl + F5.

## Testing

The following basic tests were performed:

- Application startup and grid rendering.
- Circle rasterization.
- Grid-point highlighting.
- Switching between application modes.
- Selecting and deselecting points.
- Best-fit circle generation.
- Clearing selected points and fitted circle.

## Limitations

- Circle rasterization uses a fixed distance tolerance for grid-point highlighting.
- Best-fit circle calculation requires at least three non-collinear points.
- The optional best-fit ellipse functionality has not been implemented.

## Conclusion

Both mandatory assignment problems have been implemented using the supplied Canvas framework and original C++ code.