---
layout: project
title: Predestiran Bridge Design 
description: Class project for Statics 
technologies:
  - N/A
featured: True   # change to true to always show this project on your home page
image: /assets/images/bridge_image.jpg
imagealt: Bridge
---
## Design Requirements

|Parameter| Design Specifications |
|---|---|
|Bridge Span | 12 m | 
|Truss Height | 2.0-3.0 m |
|Bridge Width | 2.0 m |
|Maximum Vertical Load | 30 kN |
|Maximum factor of safety | 2.0 | 
|Support conditions | Pin and roller | 
|Sturctural configuration | Planar, pin-jointed trss|

Loading conditions 
• The bridge must support a uniformly distributed pedestrian load equivalent to a 30 
kN total vertical load. 
• The loading must be transferred symmetrically to the two longitudinal trusses. 
• Include the self-weight of the truss members in your final design verification. 

In addition the bridge must be: 
• Rigid. 
• Constructed from straight members connected by idealized pin joints. 
• Symmetrical about the centerline of the bridge.

## Executive Summary and Design Objectives 

My plan for this design challenge is to start out with a simple geometry and build from there. I will then take into account each of my requirments from loads, material, to cross section, self weight, stress, and deformation. My design objectives are to make this a simple to construct and test bridge while also making the geometry minimal, while still fullfilling all of my requirments. 

## Intial Sketches and Proposed Truss Geometry

To begin I wanted to look at the different types of trusses that are commonly used on bridges. Three types I often saw were a Warren truss, Pratt Truss and Howe Truss. 

Pratt Truss: Vertical components carry the compresson and Diagonals toward the center support tension. These bridges are effiencet for distances from 10 - 60 m 

![Pratt Truss]({{ site.baseurl }}/assets/images/pratt.jpg)

Warren Truss: Uses equilateral or isosoceles triagnles on the diagonals to support loads. Efficent with loads that tend to move a lot ex car or railroad crossing.

![Warren Truss]({{ site.baseurl }}/assets/images/warren.jpg)

Howe Truss: Uses dainoals for compresson and tension on the vertical, this tends to be the opposite of the Pratt design. Used for wood/timber bridge desings. 

![Howe Truss]({{ site.baseurl }}/assets/images/howe.jpg)
 
 |||||||||||||||||||

Based on the different characteristics of each truss geometry I am going to model my bridge off of a simple Pratt Truss since it is ideal for the length we are required of 12 meters and only having to support pedestrians. 

Initial Sketch 

![Initial Sketch]({{ site.baseurl }}/assets/images/truss1.jpg)

## Free body diagrams 

![Free body diagrams]({{ site.baseurl }}/assets/images/fbd.jpg)


## Complete Member-Force Analysis - Method of Joints  

![Member-Force Analysis]({{ site.baseurl }}/assets/images/moj.jpg)

|Members| Force (kN) | Type|
|---|---|
|AB FG | 4.167 | Tension|
|BC EF | 4.167 | Tension|
|CD DE | 6.667 | Tension|
|AH LG | -7.512 | Compression| 
|BH FL | 2.50 | Tension|
|HC EL | 4.507 | Tension|
|HI KL | -6.667 | Compression | 
|CI EK | 1.250 | Compression | 
|ID DK | 1.502 | Tension |
|IJ JK | -7.5 | Compression | 
|DJ | 0 | Zero Force|



## Material and cross-section selection (mass calculations)

The main three types of material I was deciding between was aluminum, steel and wood. The main thing I sought to consider was the life span of the material and if it would be able to support a simple pedestrian bridge. All those things considered steel has a good combination of strength and lack of corision that makes it ideal for my future calculations. Using the basic alloy steel 4130 as it is readily available and commonly used to construct bridges. 

Mechanical Properties - taken from steelstandart.com 

|Property | Amount |
|Density | 7.85 g/cm^3|
|yeild strength | 360 Mpa |
| Modulus of Elasticity | 205 GPA | 

![Cross Section]({{ site.baseurl }}/assets/images/cs.jpg)

## Weight of the Truss

The weight of the top, bottom, vertical and diagonal supports must be taken into acount in order to correctly account for the reaction forces and make stress calculations in the future. 

![Weight]({{ site.baseurl }}/assets/images/sw.jpg)

You must then update the load each member has and redo calculations at each joint in order to account for the self weight

![Load]({{ site.baseurl }}/assets/images/updatedLoad.jpg)

![Load]({{ site.baseurl }}/assets/images/updatedLoad2.jpg)



## Stress calculation 

![Stress]({{ site.baseurl }}/assets/images/stress.jpg)

Since at the minimum factor of safety is 3.89 it is well above the required FOS of 2 so we know that the current dimensions and properties are sufficent to fullfill this requirment now all that is left is to check to ensure that the deflection does not go beyond the required amount. 

# Vertical Deflection Calculations

![Vertical Deflection]({{ site.baseurl }}/assets/images/vd.jpg)

![Vertical Deflection]({{ site.baseurl }}/assets/images/vd2.jpg)

|Member | Force (N) | Virtual force n | 
|AB FG| 0.333|2000|
|BC EF| 0.333|2000|
|CD DE| 0.667| 2000|
|AH LG| -.6009|3605.55|
|BH FL|0|3000|
|HC EL|0.6009 |3605.55|
|HI KL|-.667 |2000|
|CI EK|0.5|3000|
|ID DK|0.6009|3605.55|
|IJ JK|-1.0|2000|
|DJ |0|3000|

Total FnL (all FnL times the amount of each member added up) = 142,808,346

Since the deflection is only 8.36 mm down we know that our current dimensions and properties are sufficent to prevent going above the max deflection amount required by this design challenge. 


## Dimensioned Engineering Drawings 

![Drawing]({{ site.baseurl }}/assets/images/fs.jpg)

 
## Comparison of design iterations 

When creating my design there were many assumptions and things not taken into account. My desing started our with a very simple geometry without specified dimensions, that then got more specific and were calculated to fit the requirments. The material was a big step in the design process because by picking steel this material was strong so it allowed for the minmium orignal calculated area to be suffient in the deformation calculatoins, even including the self weight and other loads. This allowed me to keep minimal dimensions and cut down on expected weight. 

|Parameter | Final Specification|
|Material | 4130 Allow Steel| 
|Geometry| Pratt|
|Length | 12m |
|Height | 2.5 m |
|Width | 2 m |
|Members Per Truss | 21 | 
|Cross Section | 83.33 mm^2 |
|Pedestrian Load | 15 kN per side| 
|Member Self weight | 363.42 N |
|FOS Min | 3.89 |
|Max deflection | 8.36 mm |
|Truss Mass | 74.09 kg |

## Engineering recommendations
Overall choosing the Pratt truss allowed me to make a simple design and meet the FOS and deflectoin requirments. Another step to continue iterating this design and possible optimizing the cross section would be looking into buckling and how each member would connect and act. This design could also be tested with more materials to see futrther how this could continue to be optimized. Potentially making calculations with steel to see how the cross sectional area and weight stack up. 


## References

https://piersandpiles.com/different-types-of-pedestrian-bridges-load-capacities-materials-and-ideal-uses/

https://chinasteelbuildsales.com/types-of-truss-bridges/

https://steelstandart.com/grade/4130/




