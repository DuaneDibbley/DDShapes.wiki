# Usage

Click _Add_ -> _Mesh_ -> _DD Shapes_ -> _Tori_ -> _Elliptic Torus_ or press Shift+A followed by M then click _DD Shapes_ -> _Tori_ -> _Elliptic Torus_.

This creates an elliptic torus with the cross-section correctly following the ellipse. It does so by calculating the vertex normals to the ellipse and rotating the cross-section accordingly.

## Settings
##### Ring Semi-Axes
This is a 2D vector with the length of the ring's semi-axes. Setting both to the same value makes a circle. The upper value is for the semi-axis aligned with the X axis and the lower value is for the semi-axis aligned with the Y axis.
##### Ring Segments
This is the number of segements into which the ring is divided.
##### Ring Spacing
Method to use to calculate the distance between the the cross-sections along the ring.
##### Cross-Section Semi-Axes
This is a 2D vector with the length of the ring's semi-axes. Setting both to the same value makes a circle. The upper value is for the semi-axis lying on the XY plane and the lower value is for the semi-axis parallel to the Z axis
##### Cross-Section Segments
This is the number of segements into which the cross-section is divided.
##### Cross-Section Twists
This is the number of twists that the tube does when travelling along the ring.
##### Twist Amplitude
This is the angle that each twist represents.
##### Twist Type
Sets the algorithm to use for calculating the twists.
##### Cross-Section Initial Twist
Rotates the cross-section by this angle on the Y axis **before** aligning it with the ring's normal and moving it to its position. This is the starting rotation, from which the twisting is calculated.
##### Cross-Section Spacing
Method to use to calculate the distance between the vertices of the cross-section.
##### Tube Thickness Method
Method to use to calculate the thickness of the tube.

## Spacing
##### Standard Ellipse Equations
This uses the standard equations for an ellipse, which cause the sectors of the ellipse to have an equal area.
##### Equiangular Normal
This places the vertices of the ellipse such that the angle between the normals to the ellipse is constant.
##### Equirectangular Radius
This places vertices of the ellipse such that the angle between the radii is constant.
##### Equal Edge Length
**[depends on SciPy]** Place the points on the ellipse such that all edges are of equal length. This may be a bit slow.
##### Equal Arc Length
**[depends on Scipy]** This places the vertices of the ellipse at equal distance along the limit curve's arc length. This may be a bit slow.

## Twisting
Causes the torus to be twisted. This is calculated as if the distance between two adjacent cross-sections is constant along the circumference of the ring, so the appearance is affected by the ring spacing.

### Twist Type
##### Linear
Increases the twist linearly between each cross-section.  
##### Sinusoidal
Twists back and forth like a sine wave along the tube.  
Please note that with this twist type, some combinations of number of ring segments and number of twists will result in no twist, as the cross-sections will all be placed where the twist is 0.0.
##### Cardinal Sine (un-normalized)
Twists back and forth like a sinc function (sin(_x_)/_x_).  
##### Cardinal Sine (normalized)
Twists back and forth like a normalized sinc function (sin(<_pi_>x<_x_>)/(<_pi_>x<_x_>)).

### Twist amplitude
If you set the twist type to linear, you need to make sure <_number of twists_>x<_amplitude_> is divisible by 180 (if using degrees) or pi (if using radians), or you will see an abrupt twist where the first and last cross-sections are bridged together.

## Tube thickness
##### Equal Cross-Sections
Leaves the cross-sections at the size defined by the cross-section axes settings. However, if the ring is highly eccentric and/or has a very low segment count, this will cause the tube to be visibly thinner near accute angles and visibly thicker near obtuse angles.
##### Constant Tube Thickness
Scales the cross-sections to accommodate for the varying thickness with highly eccentric rings and rings with a low segment count. However, if you then subdivide using a smoothing algorithm like Catmull-Clark, this may backfire and actually make the tube visibly thicker at accute angles and visible thinner at obtuse angles.

I've not been able to find an all purpose algorithm, and these are the best I've been able to come up with so far. You need to choose on a case by case basis.