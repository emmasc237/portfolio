---
layout: project
title: Comparison in Automobile Air Conditioning System from R-134a to R-1234yf 
description: Class project for Thermodynamics
technologies:
  - N/A
featured: false   # change to true to always show this project on your home page
image: /assets/images/cycle.png
imagealt: Refrigeration cycle 
---

## Purpose 

Determine what changes when the refrigerant is changed form R-134a to R-1234yf, when the required cooling service on the air conditioning system must remian the same

## Assumptions 

-steady state operation 
-Negligable pressure losses in evaporator, condensor, and connecting lines
- Saturated vapor enters the compressor
- saturated liquid leaves the condenser 
-the expansion value is isenthalpic h4 = h3 
-Compressor isentropic efficiency is 75% for both refrigerants
-Changes in kinetic and potential energy are negligible

## Fixed Design Requirments 

-Evaporator cooling capacity 6.50 kW
-Evaporator saturation temperature 5 C
-Condesner saturation temperature 50 C
-Comprssor inlet superheat 0 K
-Condenser outlet subcooling 0 K 
-Compressor isentropic efficiency 0.75 
-Expansion valve: Isenthalpic 

## The R-1234yf Pressure Calculations

![R-1234yf Calculations]({{ site.baseurl }}/assets/images/R-1234yf_calc.jpg)

## R-1234yf state calculations 
![R-1234yf State Calculations]({{ site.baseurl }}/assets/images/R-1234yf_calc2.jpg)

## R-1234yf State Table 

Table shows pressure, temperature, enthalpy and required entropy/specific-volume values for R-1234yf

|State | Phase         | Pressure (bar) | Temp.(C) | Enthalpy (kj/kg) | Entropy (kj/kg*k) | Specific Volume (m^3/kg) |
||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||
|  1   |Saturated Vapor|        3.73075 |    5     |       366.52     |      1.5987       |         0.048235         |
|  2   |Saturated Mixture|      13.023  |    50    |       388.587    |      1.5987       |                          |
|  2s  |Superheated Vapor|      13.023  |    50    |       395.94     |      1.5987       |                          |
|  3   |Saturated Liquid |      13.023  |    50    |       269.85     |                   |                          |
|  4   |Saturated mixture |     3.73075 |    5     |       269.85     |                   |                          |

## R-1234yf Mass flow, compressor- power , COP, condenser-heat rejection, and compressor-inlet-volume-flow calculations

![R-1234yf Calculations]({{ site.baseurl }}/assets/images/R-1234yf_calc3.jpg)

## Comparison Table 

All R-134a and R-1234yf performance quantities

![R-1234yf Comparison Calculations]({{ site.baseurl }}/assets/images/R-1234yf_calc4.jpg)

| Qunatities                         | R-134a | R-1234yf | Compmarison |
|Evaporator Temp (C)                 |   5    |     5    |      =
|Evaporator Pressure (bar)           |   3.626| 3.73075  |    2.89 % increase   
|Condensor Temp (C)                  |   50   |     50   |      = 
|Condensor Pressure (bar)            |  13.189| 13.023   |    1.26 bar decrease 
|Cooling Capacity (kW)               |   6.50  |   6.50  |      = 
|Refrigerant Mass flow rate (kg/s)   |  0.05031|   0.0672|    33.57% increase
|Compressor Power (kW)               |  1.79   |  1.977  |   10.45 % increase
|Cooling COP                         |  3.63   | 3.29    |   9.37 % decrease 
|Condenser Heat Rejection (kW)       |  8.29   | 8.477   |   2.26 % increase 
|Compressor inlet volume flow (m^3/h)|  10.19  |  11.67  |   14.52 % increase
|Compressor pressure ratio           |  3.637  |  3.4907 |   decrease 

## Engineering discussion of Changes required

Based on the calculations changing the refrigerant may require changes to the compresssor and expansion valve even when the cooling capacity and evaporator temperature are unchanged is because R-1234a takes in less heat as compared to R-134a, which then makes it needed for more refrigerant to flow through in order to adjust for this. The expansion valve needs to be changed to allow more refrigerant to come throught the system and since R-1234yf needs more things flowing through the system to produce the same output there is a lot less efficicency in the system. 

In summary the switch to R-1234yf from R-134a may maintain the same cooling capacity but the new system requires more energy to operate and thus lowering the COP
