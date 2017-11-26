# Usage

Click Click _Add_ -> _Mesh_ -> _DD Shapes_ -> _Spirals_ -> _Logarithmic Spiral_  or press Shift+A followed by M then click _DD Shapes_ -> _Spirals_ -> _Logarithmic Spiral_.

This creates a golden spiral with circular cross-sections aligned with the normals to the base spiral. It can optionally twist the cross-sections in increments of 90 degrees per 90 degree turn of the spiral. To prevent it from growing to insane sizes, it spirals inwards.

## Settings
##### Turns
The number of 90 degree turns.
##### Resolution
The number of segments per 90 degree turn.
##### Initial Radius
The initial radius of the base spiral.
##### Radius Scaling
The factor by which to decrease the radius for each 90 degree turn.  
As the default is to spiral inwards, a value greater than 1 will gradually shrink the radius, i.e. spiral inwards, while a value less than 1 will gradually grow the radius, i.e. spiral outwards.  
A value of exactly 1 combined with a _Turns_ value of 4 will result in a torus, though its endpoints will not be bridged.
##### Cross-Section Segments
The number of segments into which the cross-sections are divided.
##### Cross-Section Twists
The amount of twisting of the cross-sections per 90 degree turn of the base spiral.
##### Minimum Thickness
A value that will be added to the value calculated from Thickness Scaling.  
For constant thickness, set this to the desired thickness and Thickness Scaling to 0.0.  
If Thickness Scaling is non-zero, Minimum Thickness will never be reached (technically the thickness will tend to Minimum Thickness as the number of turns approaches infinity).  
If set to high, there will be self-intersections.
##### Thickness Scaling
The ratio between the cross-section radius and the spiral radius.
##### Cap Fill Type
Fill the first and last cross-section with n-gons, triangle fans or not at all.