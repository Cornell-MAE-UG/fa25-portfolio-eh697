---
layout: project
title: MAE 3270
description: Class Assignment
image: /assets/images/torque-wrench.jpg
---

## **Collaborators:** ##
_[Elias Herrera Hernandez](mailto:eh697@cornell.edu),
[Sava Iliev](mailto:si293@cornell.edu)_

## Project Description

This semester in MAE 3270 - Mechanics of Materials, the class final homework assignment consisted of designing a horizontally-indicating torque wrench within a set of design constraints. This project provided students with the opportunity to combine multiple concepts studied in the class, focused on failure theories covering yielding, crack propagation, and fatigue, to design a mechanically sound product.

## Design Criteria

The following design criteria were stipulated in the homework assignment:

**- The wrench must sustain a fully reversed torque of T = ±600 in-lbf for 10^5 cycles.** 

**- Attain at least a deflection of 1 inch at the rated torque of 600 in-lbf.**

**- Safety factor of X0 = 2 for yield failure** 

**- Safety factor of XK = 2 for crack growth from an assumed crack of depth 0.04 inches (1 mm).**

**- Fatigue stress safety factor of XS = 1.5.**

Additionally, the selected material should be reasonably priced, reasonably machinable, recyclable, corrosion resistant, and the final design should be reasonably light.

## Hand Calculations

The selected material is a 0.5 in diameter rod of aged Ti-6Al-4V. The MATLAB code below shows the calculations performed to verify that all requirements were met:

```matlab
%% Define Geometry and Material Properties

material = "Ti-6Al-4V"
L = 18;                 % length in inches
r = 0.25;               % radius in inches
E = (16.4)*10^6;        % Poisson's ratio
s_y = (138)*10^3;       % Yield Strength in psi
I = (pi/4)*(r^4);       % Moment of Inertia
KIC =  (74.6)*10^3      % Fracture Toughness (psi sqrt(in))
s_y_fatigue = 90*10^3   % Yield Strength in psi 
a = 0.04                % crack depth in inches

T_max = 600;            % Max Torque to be rated to (lbf-in)

%% Calcs

s_max = ((T_max*r)/I);
d_max = (T_max*L^2)/(3*E*I); 

X_yield = s_y/s_max;

KI = 1.12*s_max*sqrt(pi*a);

X_crack = KIC/KI;

X_fatigue = s_y_fatigue/s_max;

disp("The maximum stress is " + s_max*.001 + " ksi")
disp("The deflection at 600 lbf-in is " + d_max + " inches")
disp("The safety factor to yielding is " + X_yield)
disp("The safety factor to crack growth for a crack depth of 0.04in is " + X_crack)
disp("The safety factor to fatigue at 10^5 cycles is " + X_fatigue)
```

This code outputs the following results:

- The deflection at 600 lbf-in is 1.2879 inches, so the deflection is greater than 1 inch

- The safety factor to yielding is 2.8225, which satisfies the minimum X0 = 2

- The safety factor to crack growth for a crack depth of 0.04in is 3.843, which satisfies the minimum XK = 2

- The safety factor to fatigue at 10^5 cycles is 1.8408, which satisfies the minimum XS = 1.5

Additionally, Granta EduPack

## CAD

After determining the dimensions that satisfy the design requirements, we created a CAD model of the torque wrench, shown below.

## Finite Element Analysis

To verify the results obtained with our hand calculations, we performed the finite element analysis shown below.