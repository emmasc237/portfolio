---
layout: project
title: Predestiran Bridge Design 
description: Class project for Statics 
technologies:
  - N/A
featured: True   # change to true to always show this project on your home page
image: /assets/images/cycle.png
imagealt: Refrigeration cycle 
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

## Executive Summary and Design Objecrives 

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
## Stress and deflection calculation 

## Stress analysis 

# Vertical Deflection Calculations

## Dimensioned Engineering Drawings 
 
## Comparison of design iterations 

## Final design drawing and engineering recommendations
