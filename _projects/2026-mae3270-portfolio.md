---
layout: project
title: MAE 3270 - Horizontally Indicating Torque Wrench
description: Class Assignment
image: /assets/images/torque-wrench.jpg
---

## **Collaborators:** ##
_[Elias Herrera Hernandez](mailto:eh697@cornell.edu),
[Sava Iliev](mailto:si293@cornell.edu)_

## Project Description

This semester in MAE 3270 - Mechanics of Materials, the class final homework assignment consisted of two parts:

First, analyzing a given baseline design for a horizontally-indicating torque wrench using hand calculations and FEA.

Second, improving the design of this horizontally-indicating torque wrench within a set of design constraints. 

This project provided students with the opportunity to combine multiple concepts studied in the class, focused on failure theories covering yielding, crack propagation, and fatigue, to design a mechanically sound product.

## Baseline Design
### Hand Calculations
The analysis is done under the assumption that the wrench will see pure bending stress caused by a point force applied at its end as shown in the FBD below:

<div style="text-align: center;">
  <img src="{{ '/assets/images/torque_wrench_fbd.png' | relative_url }}" alt="Centered Image" style="max-width:100%; height:auto;">
</div>

The MATLAB script below is used to calculate the maximum normal stress and deflection of the load point for the baseline design.

```matlab
%% Define Geometry and Material Properties

L = 16;                 % Length (in)
h = 0.45;               % Beam Height (in)
b = 0.5;                % Beam Base (in)
I = (1/12)*b*h^3;       % Moment of Inertia (in^4)
E = 32*10^6;            % Young's Modulus (psi)
y = h/2;                % Max distance from neutral axis (in)

T_max = 600;            % Max torque design is rated to (lbf-in)

%% Hand Calculations

s_max = (T_max*y)/I;
d_max = (T_max*L^2)/(3*E*I); 

disp("The maximum stress is " + s_max*.001 + " ksi")
disp("The deflection at 600 lbf-in is " + d_max + " inches")
```
This script yields the following results:

- The maximum stress is 35.5556 ksi
- The load point deflection at 600 lbf-in is 0.4214 inches

## New Design
### Design Criteria

The following design criteria were stipulated in the homework assignment:

- The wrench must sustain a fully reversed torque of T = ±600 in-lbf for 10^5 cycles.
- Attain at least a deflection of 1 inch at the rated torque of 600 in-lbf.
- Safety factor of X0 = 2 for yield failure
- Safety factor of XK = 2 for crack growth from an assumed crack of depth 0.04 inches (1 mm).
- Fatigue stress safety factor of XS = 1.5.

Additionally, the selected material should be reasonably priced, reasonably machinable, recyclable, corrosion resistant, and the final design should be reasonably light.

### Hand Calculations

The new design is analyzed using hand calculations with the same assumptions as for the baseline design (pure bending stress caused by a point force applied at its end).

The selected material is a 0.5 in diameter rod of aged Ti-6Al-4V. 

Ti-6Al-4V has the following mechanical properties:
- Yield Strength = 138 ksi
- Young's Modulus = 16.4 Msi
- Density = 0.16 lbs/in^3
- Fracture Toughness = 74.6 ksi-sqrt(in)

Further, the S-N Curve below gives a conservative yield strength at 10^5 cycles of 90ksi.

<div style="text-align: center;">
  <img src="{{ '/assets/images/ti6al4v_sn_curve.png' | relative_url }}" alt="Centered Image" style="max-width:100%; height:auto;">
</div>

The MATLAB code below shows the calculations performed to verify that all requirements were met:

```matlab
%% Define Geometry and Material Properties

material = "Ti-6Al-4V"
L = 18;                 % length (in)
r = 0.25;               % radius (in)
E = (16.4)*10^6;        % Young's Modulus (psi)
s_y = (138)*10^3;       % Yield Strength (psi)
I = (pi/4)*(r^4);       % Moment of Inertia (in^4)
csx = pi*r^2;           % Cross-Sectional Area (in^2)
vol = csx*L;            % Volume (in^3)
rho = 0.16;             % Density (lbs/in^3)
KIC =  (74.6)*10^3      % Fracture Toughness (psi-sqrt(in))
s_y_fatigue = 90*10^3   % Yield Strength (psi)
a = 0.04                % crack depth (in)
cost_unit = 12.4;        % price in USD/lbs

T_max = 600;            % Max Torque to be rated to (lbf-in)

%% Calcs

s_max = ((T_max*r)/I);
d_max = (T_max*L^2)/(3*E*I); 

X_yield = s_y/s_max;

KI = 1.12*s_max*sqrt(pi*a);

X_crack = KIC/KI;

X_fatigue = s_y_fatigue/s_max;

weight = rho*vol;

total_cost = cost_unit*weight;

disp("The maximum stress is " + s_max*.001 + " ksi")
disp("The deflection at 600 lbf-in is " + d_max + " inches")
disp("The safety factor to yielding is " + X_yield)
disp("The safety factor to crack growth for a = 0.04 in is " + X_crack)
disp("The safety factor to fatigue at 10^5 cycles is " + X_fatigue)
disp("The weight is " + weight + " lbs")
disp("The price of the wrench is $" + total_cost)
```

This code outputs the following results:

- The deflection at 600 lbf-in is 1.2879 inches, so the deflection is greater than 1 inch

- The safety factor to yielding is 2.8225, which satisfies the minimum X0 = 2

- The safety factor to crack growth for a crack depth of 0.04in is 3.843, which satisfies the minimum XK = 2

- The safety factor to fatigue at 10^5 cycles is 1.8408, which satisfies the minimum XS = 1.5

- The weight is 0.56549 lbs, which seems reasonable for a torque wrench

- The material cost for one wrench is $7.01. Though this is not a final cost (given that it does not include the price of something like a grip, the drive, and manufacturing costs), it seems like a reasonable material cost

Additionally, Granta EduPack gives the following information:

- Ti-6Al-4V has excellent resistance to fresh and salt water, weak acids, weak alkalis, UV radiatoin, and oxidation at 500C, as well as acceptable resistance to strong acids and strong alkalis.

- Ti-6Al-4V is excellent for metal casting, which would likely be the preferred manufacturing method for mass-producing a consumer product. Nonetheless, Ti-6Al-4V is also machinable enough to easily be manufactured on something like a horizontal lathe.

- Ti-6Al-4V is recyclable, satisfying the environmental constraint of this project.

### CAD

After determining the dimensions that satisfy the design requirements, we created a CAD model of the torque wrench in Solidworks, shown below.

<div style="text-align: center;">
  <img src="{{ '/assets/images/3270_TR_CAD.png' | relative_url }}" alt="Centered Image" style="max-width:100%; height:auto;">
</div>

<br>
It features an 18" long handle with 0.5" diameter made of aged Ti-6Al-4V (as determined by our hand calcs above) and a square drive of dimensions 0.375"x0.375"x0.0.4" with a 0.1" fillet at the base (as specified by the problem statement). The drive is attached to the handle via a perpendicular cylinder –– a piece that could be easily welded on to the main handle or cast with the handle as one piece.

### Finite Element Analysis

To verify the results obtained with our hand calculations, we performed the finite element analysis shown below.

To model a 600 in-lbs torque, we applied a 33.33 lbf force at the end of the 18" long handle (33.33*18=600) with a fixed constraint on the square drive as specified by the problem statement. 

<div style="text-align: center;">
  <img src="{{ '/assets/images/3270_TR_Setup.png' | relative_url }}" alt="Centered Image" style="max-width:100%; height:auto;">
</div>

<br>
We then solved for Von Mises stress (since Ti-6Al-4V is ductile) and total deformation. When plotting the stress, we both plotted stress over the entire wrench as well as just the handle, since the sharp edges on the square drive created stress concentrations that resulted in a misleading max stress unrelated to our handle-only calculations. Stress is shown below. 

<div style="text-align: center;">
  <img src="{{ '/assets/images/3270_Full_TR_Results.png' | relative_url }}" alt="Centered Image" style="max-width:100%; height:auto;">
</div>

<div style="text-align: center;">
  <img src="{{ '/assets/images/3270_TR_Results.png' | relative_url }}" alt="Centered Image" style="max-width:100%; height:auto;">
</div>
<br>
When probing just the handle part of the torque wrench, the max stress is 48.835 ksi. This yields an FOS of 2.825. Our hand calculations predicted an FOS of 2.823 so these results agree extremely well (0.07% relative difference). The marginally different FOS values are likely due to the small amount of additional fillet material at the base of  the CAD model and the finite number of elements in the Ansys model. Deformation is also shown below. 

<div style="text-align: center;">
  <img src="{{ '/assets/images/3270_TR_Deflection.png' | relative_url }}" alt="Centered Image" style="max-width:100%; height:auto;">
</div>
<br>
Deflection at the handle is 1.31" relative to a predicted 1.29" (1.54% relative difference). These results agree well and the difference is also explainable by the discrepancy between a single solid cylinder and our full CAD model –– in the CAD model, the driver connector is able to twist in torsion which adds additional compliance.

## Reflection
1. <b>Other manufacturing and selling considerations</b>: If we were going to manufacture and sell our design, we would first and foremost want it to be recyclable and corrosion resistant so that it could last a long time in adverse conditions and not be harmful to discard when its life was over. This would likely involve minimal plastic / non-metal components. A primarily metal construction would also increase aesthetic value. 

2. <b>Additional knowledge and skills required to fully design, cost and manufacture a torque wrench:</b> If I actually needed to get this design to market from scratch, I would need to learn a lot about the economics of selling a commodity manufactured on a large scale, particularly with regards to pricing and advertising / finding dealers. I would also want to learn more about how how casting works as a manufacturing process. 

3. <b>Aquiring the requisite knowledge:</b> Beyond Google search and AI, I would turn to academic / industry experts, classes, libraries, and textbooks. In my opinion, talking to more knowledgeable people who are also passionate about the same subject is the most effective way to learn. 

4. <b>Why is lifelong learning essential? How do I plan to approach it?</b> Lifelong learning is essential because it's the only way to become a better person. With reference to being a good engineer specifically, it is what will allow me to make the most meaningful contributions to the world that I possibly can. I plan on being a lifelong learner by never allowing myself to become complacent with what I know and can do (I don't think this will be insanely hard –– I get bored easily).