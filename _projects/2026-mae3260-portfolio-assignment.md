---
layout: project
title: MAE 3230
description: Class Assignment
image: /assets/images/ECVT.png
---


## **Collaborators:**
_[Andrew Peene](mailto:cjf226@cornell.edu), [Connor Hyde](mailto:eh697@cornell.edu), [Elias Herrera Hernandez](mailto:eh697@cornell.edu), [Trevor Boshnack](mailto:rjg327@cornell.edu)_

# MAE 3260 Final Group Work: Exploring a System of Interest — Report

**Title:** Shift Happens

**Topic of Interest:** Feedback Control Analysis of an Electronically Actuated Continuously Variable Transmission

## Abstract

In the Baja SAE competition, engines are kept at their optimal operating RPM with the use of a CVT since the provided engines have a relatively narrow power band. In this project, we create a controller for a motor that linearly actuates the CVT sheaves to keep the gear ratio of the car at what will allow the engine to operate at a designated RPM. The goal of the eCVT is to keep changing the gear ratio so that there is little change in engine RPM as it is pulled in different directions from the car accelerating and decelerating.

In this report, we explore three options for the controller of this system: PD, PI, and PID control. We evaluate the performance of each controller and determine the best choice based on the following metrics:

- **Target RPM:** 3000 ± 50 RPM
- **Settling time:** Less than 0.5 seconds
- **Maximum overshoot:** 200 RPM
- **Motor saturation:** Gear ratio bounds corresponding to [-0.45 inch, 0.45 inch]

## Students and Roles

| Student | Task / Role |
|---|---|
| Andrew Peene | Create a PID controller and block diagram. Write about the system response when given engine performance data. |
| Connor Hyde | Create a PD controller and PD-specific block diagram, compare the PD controller to other controllers, and work on the report with the group. |
| Elias Herrera Hernandez | Create a PI controller and block diagram, discuss performance metrics. |
| Trevor Boshnack | Compile data and create Simulink models for different controllers. |

## MAE 3260 Concepts and Skills Used

- Feedback control
- PD (proportional-derivative control)
- PI (proportional-integral control)
- PID (proportional-integral-derivative control)
- Performance metrics
- Rise time
- Settling time
- Maximum overshoot
- Controller saturation

---

## eCVT Overview

In relatively low-power vehicles such as scooters and ATVs, rubber V-belt CVTs are utilized to optimize power output from the engine. Engines operate at a maximum power output at a certain RPM dubbed the "power band." In the Baja SAE competition, the acceptable power band is quite narrow, such that the CVT is tuned to keep the engine within 50 RPM of the 3000 RPM power band. Cornell Baja has previously implemented a mechanically regulating system, but is now developing a version in which a motor actuates the clutch to create a certain gear ratio. The linear position of a sheave on the driving pulley corresponds to a gear ratio from 0.75 to 2.21.

The RPM of the engine is dependent on the gear ratio of the eCVT and the speed of the car. Therefore, there is a gear ratio for a given vehicle speed that will allow the engine to operate at power band. Under full traction, the speed of the car should be directly proportional to the RPM of the driven clutch. Therefore, the only sensors needed to draw the engine to power band are:

- A Hall-effect sensor pointed at the driven clutch.
- A linear encoder for motor position.

From this, we can derive vehicle speed, engine RPM, and gear ratio.

A closed-loop system was created to actively change the gear ratio to keep the engine at power band. The speed of the driven clutch is multiplied by the current gear ratio to find the current engine RPM. This is allowed due to negligible speed losses in a rubber V-belt CVT [1]. This is then compared against the target RPM to yield an error. This goes through a controller and a transfer function to output a position that the motor should move to. The motor position is put into a lookup table to identify the corresponding gear ratio for the current motor position. This is then compared to the current driven clutch RPM (which is based on the vehicle speed) to determine the new engine RPM.

## Physical Parameters of the System

The linear actuator travels a total of 0.9 inches to fully shift from low-end to high-end. The linear actuation mechanism used makes it such that the position of the linear actuator has a negative linear relationship with gear ratio. Centered about zero, the actuator starts at a linear position of -0.45 inches, where the gear ratio is 2.21. At a position of 0.45 inches, the gear ratio is 0.75.

Therefore, the equation we input into our lookup table is:

{% raw %}
$$
\text{Gear ratio}=-1.627(\text{linear position})+1.482
$$
{% endraw %}

For a simplified version of a transfer function, we can use the requirement that the time to steady state is 0.5 seconds. This allows us to find an approximate amount we can drive the motor within a given time without needing to account for things like ball screw inertia, ball screw efficiency, bevel gear inertia, bevel gear efficiency, linear actuating mass, bearing drag, motor damping, etc.

Since the motor in the eCVT was selected with the requirement that it must be able to fully shift the gear ratio in less than 0.5 seconds, it is known that the required time to steady state can be achieved from any position. This assumption will detract from the performance ability that a more complicated model may have, but still meet the requirements we set in a way that is known to be achievable.

For the time constant, we chose to find the time it would take to get within 99% of the target value due to the acceptable error (50/3000 = 1.6%). This transfers to position since engine RPM and motor position are directly proportional.

{% raw %}
$$
t_{99\%}=\frac{0.5\text{ s}}{5}=0.1\text{ s}
$$
{% endraw %}

{% raw %}
$$
G(s)=\frac{1}{0.1s+1}
$$
{% endraw %}

We wanted to use an initial condition that the gear ratio begins in low-end for when we model a stop-start acceleration. This corresponds to a starting linear actuation position of 0.45 inches. To model this, we opted to use a state-space block instead of a transfer function following the controller.

{% raw %}
$$
\dot{x}=Ax+Bu,\qquad y=Cx+Du
$$
{% endraw %}

{% raw %}
$$
(0.1s+1)X(s)=U(s)
$$
{% endraw %}

{% raw %}
$$
0.1\dot{x}+x=u
$$
{% endraw %}

{% raw %}
$$
\dot{x}=(-10)x+(10)u,\qquad y=x
$$
{% endraw %}

{% raw %}
$$
x(0)=-0.45
$$
{% endraw %}

### Block Diagram

<div style="text-align: center;">
  <img src="{{ '/assets/images/ecvt-block-diagram.png' | relative_url }}" alt="Overall block diagram" style="max-width:100%; height:auto;">
</div>

*Figure 1: Overall block diagram.*

## Controller Performance Goals

**Step 1:** Engine RPM is brought to within 50 RPM of 3000 RPM within 0.5 seconds.

**Step 2:** Keep the engine within 50 RPM of 3000 RPM as the car is accelerating or decelerating. This is represented by a changing driven-clutch RPM. We took driven-clutch RPM data from the Cornell Baja Racing team's car for acceleration under a "near optimal" mechanical tune to ensure that the eCVT controller could keep the engine at power band when the car is accelerating at its fastest.

<div style="text-align: center;">
  <img src="{{ '/assets/images/driven-clutch-input.png' | relative_url }}" alt="Driven clutch RPM versus time" style="max-width:100%; height:auto;">
</div>

*Figure 2: Test data for driven-clutch RPM versus time.*

---

## PD Controller

The PD control law, with bias \(x_0\) added to the controller output, is

{% raw %}
$$
u(t)=x_0+K_Pe(t)+K_D\frac{de}{dt}
$$
{% endraw %}

With no integrator, zero error gives zero output, so \(x_0\) must be the position that holds 3000 RPM (gear ratio = 3000/3000 = 1):

{% raw %}
$$
-1.627x_0+1.482=1
$$
{% endraw %}

{% raw %}
$$
x_0=0.296\text{ in}
$$
{% endraw %}

Linearizing \(\omega_E=G_R\cdot\omega_T\) about this point gives the plant (gain in RPM per inch of motor travel):

{% raw %}
$$
|K|=1.627(3000)=4882
$$
{% endraw %}

{% raw %}
$$
G(s)=\frac{4882}{0.1s+1}
$$
{% endraw %}

### Choosing \(K_P\)

For a 10% drop in driven RPM (3000 to 2700), \(e_{ss}\) must stay under 50 RPM, and the P term must not exceed the 0.746 inches of travel below \(x_0\):

{% raw %}
$$
e_{ss}=\frac{300}{1+4393K_P}<50
$$
{% endraw %}

{% raw %}
$$
K_P>0.00114
$$
{% endraw %}

{% raw %}
$$
300K_P<0.746
$$
{% endraw %}

{% raw %}
$$
K_P<0.00249
$$
{% endraw %}

We chose

{% raw %}
$$
K_P=0.0020485
$$
{% endraw %}

which gives an approximate steady-state error of 30 RPM.

### Choosing \(K_D\)

Starting in low gear (\(x(0)=-0.45\) in, 6643 RPM), the saturated motor gives

{% raw %}
$$
x(t)=0.45-0.9e^{-10t}
$$
{% endraw %}

{% raw %}
$$
e(t)=4394e^{-10t}-750
$$
{% endraw %}

The minimum possible time to reach the target tolerance is

{% raw %}
$$
t_{\min}=\frac{1}{10}\ln\left(\frac{4394}{800}\right)=0.170\text{ s}
$$
{% endraw %}

The motor leaves saturation when

{% raw %}
$$
K_Pe+K_D\dot{e}=0.154\text{ in}
$$
{% endraw %}

with

{% raw %}
$$
\dot{e}=-10(e+750)
$$
{% endraw %}

The error at the instant the motor exits saturation and the effective time constant are

{% raw %}
$$
e_{\text{exit}}=
\frac{0.154+7500K_D}{K_P-10K_D}
$$
{% endraw %}

{% raw %}
$$
\tau_{\text{eff}}=
\frac{0.1+4882K_D}{1+4882K_P}
$$
{% endraw %}

The settling-time estimate is

{% raw %}
$$
t_s=
\frac{1}{10}\ln\left(\frac{4394}{e_{\text{exit}}+750}\right)
+\tau_{\text{eff}}\ln\left(\frac{e_{\text{exit}}}{50}\right)<0.5
$$
{% endraw %}

D pulls the motor off its limit early and lengthens \(\tau_{\text{eff}}\), so \(K_D\) must stay small. We chose \(K_D=0.00005\) with filter \(N=10\), giving \(t_s=0.303\) seconds (0.171 seconds with \(K_D=0\)).

### Constant Secondary RPM of 3000

<div style="text-align: center;">
  <img src="{{ '/assets/images/pd-step-response.png' | relative_url }}" alt="PD controller response at constant secondary RPM" style="max-width:100%; height:auto;">
</div>

*Figure 3: PD controller response with constant secondary RPM of 3000.*

- **Time to reach ±50 RPM:** 0.303382 s
- **Steady-state error:** 0
- **Overshoot:** 0
- **Motor saturated at:** +0.45 in for 0.149 s
- **Final position:** \(x_0=0.296\) in

With \(K_D=0\), the time to reach ±50 RPM is 0.171 seconds, compared with 0.303 seconds with \(K_D=0.00005\).

### Test Data for Variable Driven-Clutch RPM

<div style="text-align: center;">
  <img src="{{ '/assets/images/pd-variable-response.png' | relative_url }}" alt="PD controller response with variable driven clutch RPM" style="max-width:100%; height:auto;">
</div>

*Figure 4: PD controller response with variable driven-clutch RPM test data.*

The engine holds near 3000 RPM only while driven RPM is between 1355 and 4000. Outside that range, the gear ratio limits (0.75 to 2.21) set engine speed, peaking at 4460 RPM at \(t=10.4\) seconds. The dip to about 2700 RPM near \(t=25\) seconds is PD's steady-state offset.

The commanded motor position reaches its ±0.45-inch limits whenever 3000 RPM is out of reach:

- Low gear before approximately \(t=1\) second and after approximately \(t=54\) seconds.
- High gear from approximately 3 to 14 seconds and 30 to 42 seconds.
- Near \(t=25\) seconds, it reaches only approximately -0.34 inches, leaving the engine near 2700 RPM.

### PD Controller Takeaways

- **Startup with driven RPM held at 3000:** PD meets every specification, with 0.303 seconds to reach ±50 RPM, zero steady-state error, and no overshoot. The motor is saturated for the first 0.149 seconds.
- **D costs speed on large startups:** With \(K_D=0\), the engine reaches ±50 RPM in 0.171 seconds, essentially the 0.170-second physical limit. D pulls the motor off its limit early; its damping only pays off for small, sudden disturbances.
- **Test data:** The 0.75 to 2.21 gear ratio range can hold 3000 RPM only while driven RPM is between 1355 and 4000. Outside that window, the response is set by hardware, and every controller gives the same result.
- **PD's fixed bias:** The fixed bias is exact only at 3000 driven RPM, so it stays within ±50 RPM only for driven RPM of approximately 2530 to 3660. Near \(t=25\) seconds, it sits about 300 RPM low. An integrator (PI or PID) should remove this offset.

---

## PI Controller

The PI control law is given by

{% raw %}
$$
u(t)=u_P(t)+u_I(t)
$$
{% endraw %}

{% raw %}
$$
u(t)=K_Pe(t)+K_I\int_0^t e(\tau)\,d\tau
$$
{% endraw %}

Which gives the transfer function

{% raw %}
$$
C(s)=\frac{U(s)}{E(s)}=K_P+\frac{K_I}{s}
$$
{% endraw %}

For the plant

{% raw %}
$$
G(s)=\frac{1}{0.1s+1}
$$
{% endraw %}

the closed-loop transfer function is

{% raw %}
$$
\frac{Y(s)}{R(s)}
=
\frac{C(s)G(s)}{1+C(s)G(s)}
$$
{% endraw %}

Substituting the PI controller and simplifying gives

{% raw %}
$$
\frac{Y(s)}{R(s)}
=
\frac{K_Ps+10K_I}
{s^2+10(1+K_P)s+10K_I}
$$
{% endraw %}

This transfer function gives that, for a PI controller,

{% raw %}
$$
\omega_n^2=10K_I
$$
{% endraw %}

and

{% raw %}
$$
2\zeta\omega_n=10(1+K_P)
$$
{% endraw %}

Thus, we can solve for the necessary \(K_P\) and \(K_I\) to achieve our desired system performance metrics.

### Settling-Time Requirement

For the settling time, \(t_s<0.5\) seconds:

{% raw %}
$$
t_s\approx\frac{4}{\zeta\omega_n}
$$
{% endraw %}

{% raw %}
$$
\frac{4}{\zeta\omega_n}<0.5
$$
{% endraw %}

{% raw %}
$$
2\zeta\omega_n>16
$$
{% endraw %}

Using the previously derived relationship,

{% raw %}
$$
10(1+K_P)>16
$$
{% endraw %}

{% raw %}
$$
\boxed{K_P>0.6}
$$
{% endraw %}

### Maximum-Overshoot Requirement

Our desired maximum overshoot of 200 RPM is equivalent to

{% raw %}
$$
M_O=\frac{200}{3000}\times100\%=6.67\%
$$
{% endraw %}

To obtain this maximum overshoot,

{% raw %}
$$
100\exp\left(\frac{-\pi\zeta}{\sqrt{1-\zeta^2}}\right)<6.67
$$
{% endraw %}

{% raw %}
$$
\exp\left(\frac{-\pi\zeta}{\sqrt{1-\zeta^2}}\right)<0.0667
$$
{% endraw %}

Solving for the damping ratio gives

{% raw %}
$$
\zeta^2>0.4262
$$
{% endraw %}

{% raw %}
$$
\boxed{\zeta>0.6528}
$$
{% endraw %}

Which we can pair with the previously found settling-time requirement to find that

{% raw %}
$$
\omega_n>\frac{16}{2\zeta}
$$
{% endraw %}

{% raw %}
$$
\boxed{\omega_n>12.25}
$$
{% endraw %}

And finally, taking \(\omega_n^2=10K_I\),

{% raw %}
$$
10K_I>(12.25)^2
$$
{% endraw %}

{% raw %}
$$
\boxed{K_I>15.02}
$$
{% endraw %}

### PI Simulation Results

<div style="text-align: center;">
  <img src="{{ '/assets/images/pi-response.png' | relative_url }}" alt="PI controller simulation results" style="max-width:100%; height:auto;">
</div>

*Figure 5: PI controller simulation results.*

**Driven clutch at constant 3000 RPM:**

- 0.284 seconds to reach 3050 RPM.

**Variable driven-clutch RPM:**

- Holds RPM to within approximately 20 RPM when not saturated.

---

## PID Controller

Let \(x\) be actuator position, \(u\) the commanded position, \(w\) the driven-clutch speed, and \(y\) the engine speed. The PID design uses the first-order actuator model with a time constant of 0.1 seconds:

{% raw %}
$$
A=-10,\qquad B=10,\qquad C=1,\qquad D=0
$$
{% endraw %}

The actuator and gear-ratio equations are

{% raw %}
$$
0.100\dot{x}+x=u
$$
{% endraw %}

{% raw %}
$$
y=w(1.482-1.627x)
$$
{% endraw %}

At the nominal clutch speed of 3000 RPM, the engine reaches the 3000 RPM target at a gear ratio of 1. The corresponding actuator position is the feedforward bias \(x_b\). At fixed clutch speed, increasing actuator position lowers engine speed, so the controller uses \(e=y-r\) with positive gains.

{% raw %}
$$
x_b=\frac{1.482-1}{1.627}=0.296251\text{ in}
$$
{% endraw %}

The linearized plant is

{% raw %}
$$
\frac{\Delta Y(s)}{\Delta U(s)}
=
\frac{-4881}{0.100s+1}
$$
{% endraw %}

### PID Controller Design

The controller output \(v\) is a correction to the bias. The proportional term responds to the current error, the integral term removes steady-state error when the target is reachable, and the derivative term responds to changes in error. A first-order filter keeps the derivative gain finite at high frequency.

{% raw %}
$$
C(s)=\frac{V(s)}{E(s)}
=K_P+\frac{K_I}{s}+\frac{K_DNs}{s+N}
$$
{% endraw %}

Let \(g=4881\ \text{RPM/in}\) be the magnitude of the nominal plant gain and \(\tau=0.100\) seconds. In the unsaturated loop, substituting

{% raw %}
$$
\Delta U=C(s)(\Delta Y-\Delta R)
$$
{% endraw %}

into the plant gives the characteristic equation

{% raw %}
$$
1+\frac{gC(s)}{\tau s+1}=0
$$
{% endraw %}

Clearing the denominators gives

{% raw %}
$$
\begin{aligned}
D(s)={}&\tau s^3\\
&+[1+\tau N+g(K_P+NK_D)]s^2\\
&+[N+g(NK_P+K_I)]s\\
&+gNK_I
\end{aligned}
$$
{% endraw %}

We chose \(N=50\ \text{s}^{-1}\), corresponding to a filter time constant of 0.02 seconds. The target poles are \(-15\), \(-25\), and \(-75\ \text{s}^{-1}\). A single mode at \(-15\ \text{s}^{-1}\) would decay from the startup error of 3642 RPM to 50 RPM in about 0.286 seconds. This estimate guided the choice of pole locations. We checked the actual settling time and overshoot in the saturated simulation.

{% raw %}
$$
\begin{aligned}
D^*(s)
&=(s+15)(s+25)(s+75)\\
&=s^3+115s^2+3375s+28125
\end{aligned}
$$
{% endraw %}

The leading coefficient of \(D(s)\) is \(\tau\), so we match \(D(s)\) to \(\tau\) times the desired monic polynomial. The constant term gives the integral gain. The coefficients of \(s\) and \(s^2\) then give the proportional and derivative gains, respectively.

{% raw %}
$$
K_I=\frac{\tau(28125)}{gN}
=1.15243\times10^{-2}
\frac{\text{in}}{\text{RPM}\cdot\text{s}}
$$
{% endraw %}

{% raw %}
$$
K_P=\frac{\tau(3375-N-gK_I)}{gN}
=9.47552\times10^{-4}
\frac{\text{in}}{\text{RPM}}
$$
{% endraw %}

{% raw %}
$$
K_D=\frac{\tau(115)-1-\tau N-gK_P}{gN}
=3.58533\times10^{-6}
\frac{\text{in}\cdot\text{s}}{\text{RPM}}
$$
{% endraw %}

### PID Simulation Results

<div style="text-align: center;">
  <img src="{{ '/assets/images/pid-response.png' | relative_url }}" alt="Recorded driven-clutch speed and simulated PID engine speed" style="max-width:100%; height:auto;">
</div>

*Figure 6: Recorded driven-clutch speed (top) and simulated engine speed under PID control (bottom). The shaded band indicates the 2950–3050 RPM engine-speed tolerance.*

We evaluated the PID controller in Simulink by replaying the corrected Cornell Baja driven-clutch speed recording. The file contained 6,313 samples at 0.01-second intervals over 63.12 seconds. We linearly interpolated the recorded input and held the engine-speed reference at 3000 RPM. The actuator started at its maximum gear ratio because the recorded clutch speed began near zero.

The simulated engine speed stayed within the 2950–3050 RPM tolerance band for 46.7% of all samples. The recorded clutch speed ranged from 3.6 to 5951 RPM. Given the modeled CVT ratio limits, the engine tolerance band was reachable only at clutch speeds of approximately 1332–4067 RPM. At the recorded peak of 5951 RPM, even the minimum CVT ratio corresponded to an engine speed of about 4462 RPM.

Within the feasible clutch-speed range, the PID held the simulated engine within tolerance for 97.7% of samples, with an RMS tracking error of 18.3 RPM. The largest absolute error in that range was 107.2 RPM at 1.38 seconds, when the simulated engine reached 3107.2 RPM. The linear actuator displacement limits account for most out-of-band samples, while the peak error shows that the controller also exceeded the tolerance during a transient when the band was reachable.

---

## Results

As expected, the engine goes into overdrive at top recorded secondary speeds since the ratio was chosen balancing CVT efficiency and engine efficiency. This was seen from the engine RPM revving over power band due to the motor being saturated.

The PI controller was marginally better than the PID and PD controllers in how fast it was able to get the engine to power band (0.28 seconds) under a constant vehicle speed. Under the vehicle accelerating and decelerating, the PI controller also was able to respond faster than the PID controller and saw less variation.

Therefore, for this system we would opt to use a **PI controller for preliminary physical testing**.

## References

[1] T.F. Chen, D.W. Lee, and C.K. Sung, “An experimental study on transmission efficiency of a rubber V-belt CVT”, *Mechanism and Machine Theory*, Volume 33, Issue 4, pp. 351–363, 1998.
