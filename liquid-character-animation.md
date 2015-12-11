## Character skin waves

- Use vertex shader with some noise to add moving waves
- [perlin noise?](http://http.developer.nvidia.com/GPUGems2/gpugems2_chapter26.html)

## Character bisection

Method 1:

- Use vertex shader to spherify the mesh, extrude it, divide it, then return to the original mesh gradually, scaled down.

Method 2:

- Use vertex shader to extrude the mesh and geometry shader to create the dividing topology on the fly
