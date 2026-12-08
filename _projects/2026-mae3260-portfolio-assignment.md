---
layout: project
title: MAE 3230
description: Class Assignment
image: /assets/images/ECVT.png
---

# Shift Happens

**MAE 3260 Final Group Work: Exploring a System of Interest — Report**

**Topic of Interest:** Feedback Control Analysis of an Electronically Actuated Continuously Variable Transmission

## Collaborators

_[Andrew Peene](mailto:cjf226@cornell.edu), [Connor Hyde](mailto:eh697@cornell.edu), [Elias Herrera Hernandez](mailto:eh697@cornell.edu), and [Trevor Boshnack](mailto:rjg327@cornell.edu)_

## Abstract

In the Baja SAE competition, engines are kept at their optimal operating RPM with the use of a continuously variable transmission (CVT), since the provided engines have a relatively narrow power band. In this project, we create a controller for a motor that linearly actuates the CVT sheaves to keep the gear ratio of the car at the value that allows the engine to operate at a designated RPM. The goal of the electronically actuated CVT (eCVT) is to continually change the gear ratio so that there is little change in engine RPM as the car accelerates and decelerates.

We explore three options for the controller of this system: proportional-derivative (PD), proportional-integral (PI), and proportional-integral-derivative (PID) control. We evaluate the performance of each controller and determine the best choice based on the following metrics:

- **Target RPM:** \(3000 \pm 50\ \mathrm{RPM}\)
- **Settling time:** less than \(0.5\ \mathrm{s}\)
- **Maximum overshoot:** \(200\ \mathrm{RPM}\)
- **Actuator travel:** limited to the gear-ratio bounds corresponding to \([-0.45,\ 0.45]\) inches

## Students and Roles

| Student | Task / Role |
|---|---|
| Andrew Peene | Create a PID controller and block diagram; write about the system response when given engine performance data. |
| Connor Hyde | Create a PD controller and PD-specific block diagram; compare the PD controller to the other controllers and work on the report. |
| Elias Herrera Hernandez | Create a PI controller and block diagram; discuss performance metrics. |
| Trevor Boshnack | Compile data and create Simulink models for the different controllers. |

## MAE 3260 Concepts Used

- **Feedback control**
  - PD (proportional-derivative control)
  - PI (proportional-integral control)
  - PID (proportional-integral-derivative control)
- **Performance metrics**
  - Rise time
  - Settling time
  - Maximum overshoot
  - Controller saturation

---

## eCVT Overview

In relatively low-power vehicles such as scooters and ATVs, rubber V-belt CVTs are used to optimize engine power output. Engines operate at maximum power output at a certain RPM, known as the *power band*. In the Baja SAE competition, the acceptable power band is quite narrow, so the CVT is tuned to keep the engine within 50 RPM of the 3000 RPM power band. Cornell Baja has previously implemented a mechanically regulating system, but is now developing a version in which a motor actuates the clutch to create a desired gear ratio. The linear position of a sheave on the driving pulley corresponds to a gear ratio from 0.75 to 2.21.

The engine RPM depends on the eCVT gear ratio and the speed of the car. Therefore, for a given vehicle speed, there is a gear ratio that allows the engine to operate at its power band. Under full traction, vehicle speed should be directly proportional to the RPM of the driven clutch. The sensors needed to regulate engine RPM are therefore:

- A Hall-effect sensor pointed at the driven clutch.
- A linear encoder measuring motor position.

These measurements allow vehicle speed, engine RPM, and gear ratio to be determined.

A closed-loop system was created to actively change the gear ratio and keep the engine at its power band. The driven-clutch speed is multiplied by the current gear ratio to find the current engine RPM. This is reasonable because speed losses in a rubber V-belt CVT are negligible [1]. The calculated engine RPM is compared with the target RPM to produce an error. The error passes through a controller and actuator transfer function to produce a commanded motor position. The motor position is then passed through a lookup table to identify the corresponding gear ratio. Finally, that ratio is multiplied by the driven-clutch RPM (which is based on vehicle speed) to determine the new engine RPM.

## Physical Parameters of the System

The linear actuator travels a total of 0.9 inches to fully shift from the low end to the high end. The actuation mechanism gives the linear actuator position a negative linear relationship with gear ratio:

- At \(-0.45\) inches, the gear ratio is 2.21.
- At \(+0.45\) inches, the gear ratio is 0.75.

The lookup-table relationship is

\[
\boxed{\text{Gear ratio}=-1.627(\text{linear position})+1.482}
\]

### Simplified Actuator Model

For a simplified transfer function, we use the requirement that the time to steady state is 0.5 seconds. This gives an approximate model for how quickly the motor can move without accounting for ball-screw inertia or efficiency, bevel-gear inertia or efficiency, linear-actuating mass, bearing drag, or motor damping.

Because the motor was selected to fully shift the gear ratio in less than 0.5 seconds, the required settling time should be achievable from any starting position. A more complicated model could provide a more detailed prediction, but this simplified model is based on a performance requirement known to be achievable.

We use the time required to reach 99% of the target value. The acceptable RPM error is \(50/3000=1.6\%\), and engine RPM and motor position are directly proportional. For a first-order system,

\[
t_{99}\approx 5\tau
\]

\[
\tau=\frac{0.5\ \mathrm{s}}{5}=0.1\ \mathrm{s}
\]

Thus, the actuator transfer function is

\[
\boxed{G(s)=\frac{1}{0.1s+1}}
\]

We want the gear ratio to begin at the low end when modeling a stop-start acceleration. This corresponds to an initial linear actuator position of \(+0.45\) inches. To model this initial condition, we use a state-space block after the controller rather than only a transfer-function block:

\[
\dot{x}=Ax+Bu,\qquad y=Cx+Du
\]

\[
0.1\dot{x}+x=u
\]

\[
\dot{x}=-10x+10u,\qquad y=x
\]

\[
x(0)=-0.45
\]

### Overall Block Diagram

![Overall eCVT feedback-control block diagram](/assets/images/ecvt-block-diagram.png)

*Figure 1. Overall block diagram.*

## Controller Performance Goals

We evaluate the controllers against two operating conditions:

**Step 1:** Bring engine RPM to within 50 RPM of 3000 RPM within 0.5 seconds.

**Step 2:** Keep engine RPM within 50 RPM of 3000 RPM as the car accelerates or decelerates. This is represented by a changing driven-clutch RPM.

For the second condition, we use driven-clutch RPM data recorded from the Cornell Baja Racing team's car during acceleration under a “near optimal” mechanical tune. This tests whether the eCVT controller can keep the engine in its power band when the car is accelerating at its fastest.

![Driven-clutch RPM test data versus time](/assets/images/driven-clutch-input.png)

*Figure 2. Test data for driven-clutch RPM versus time.*

---

## PD Controller

The PD control law, with a bias \(x_0\) added to the controller output, is

\[
u(t)=x_0+K_Pe(t)+K_D\frac{de}{dt}
\]

With no integrator, zero error gives zero controller output. Therefore, \(x_0\) must be the actuator position that holds 3000 RPM. At a driven-clutch speed of 3000 RPM, the required gear ratio is \(3000/3000=1\):

\[
-1.627x_0+1.482=1
\]

\[
\boxed{x_0=0.296\ \mathrm{in}}
\]

Linearizing \(\omega_E=G_R\omega_T\) about this operating point gives the plant gain in RPM per inch of motor travel:

\[
|K|=1.627(3000)=4882
\]

\[
\boxed{G(s)=\frac{4882}{0.1s+1}}
\]

### Choosing \(K_P\)

For a 10% drop in driven RPM (from 3000 to 2700 RPM), the steady-state error must remain below 50 RPM. The proportional term must also remain within the 0.746 inches of available travel below \(x_0\):

\[
e_{ss}=\frac{300}{1+4393K_P}<50
\]

\[
\boxed{K_P>0.00114}
\]

The proportional term must also satisfy

\[
300K_P<0.746
\]

\[
\boxed{K_P<0.00249}
\]

We choose

\[
\boxed{K_P=0.0020485}
\]

which gives a steady-state error of approximately 30 RPM for the specified 10% driven-speed drop.

### Choosing \(K_D\)

Starting in low gear, \(x(0)=-0.45\) inches and the initial engine speed is 6643 RPM. While the motor is saturated, its position and the error are

\[
x(t)=0.45-0.9e^{-10t}
\]

\[
e(t)=4394e^{-10t}-750
\]

The minimum possible time to reach the target tolerance is

\[
t_{\min}=\frac{1}{10}\ln\left(\frac{4394}{800}\right)
=0.170\ \mathrm{s}
\]

This is the fastest possible response under the actuator model.

The motor leaves saturation when

\[
K_Pe+K_D\dot e=0.154\ \mathrm{in}
\]

where

\[
\dot e=-10(e+750)
\]

The error at the instant the motor exits saturation and the effective time constant of the subsequent first-order loop are

\[
e_{\mathrm{exit}}=
\frac{0.154+7500K_D}{K_P-10K_D}
\]

\[
\tau_{\mathrm{eff}}=
\frac{0.1+4882K_D}{1+4882K_P}
\]

The settling-time estimate is

\[
t_s=
\frac{1}{10}\ln\left(\frac{4394}{e_{\mathrm{exit}}+750}\right)
+\tau_{\mathrm{eff}}\ln\left(\frac{e_{\mathrm{exit}}}{50}\right)
<0.5
\]

Derivative control pulls the motor off its travel limit early and lengthens the effective time constant, so \(K_D\) must remain small. We choose \(K_D=0.00005\), with derivative filter \(N=10\). This gives \(t_s=0.303\) seconds, compared with 0.171 seconds when \(K_D=0\).

### PD Response at Constant Driven-Clutch Speed

![PD controller step-response and actuator-position plots](/assets/images/pd-step-response.png)

*Figure 3. PD controller response with constant secondary (driven-clutch) RPM of 3000.*

The simulated results are:

- Time to reach \(\pm 50\) RPM: **0.303382 s**
- Steady-state error: **0 RPM**
- Overshoot: **0 RPM**
- Motor saturation: **+0.45 in for 0.149 s**
- Final actuator position: approximately **\(x_0=0.296\) in**

With \(K_D=0\), the time to reach \(\pm 50\) RPM is 0.171 seconds, compared with 0.303 seconds for \(K_D=0.00005\).

### PD Response with Variable Driven-Clutch RPM

![PD controller response to variable driven-clutch RPM test data](/assets/images/pd-variable-response.png)

*Figure 4. PD engine-speed and commanded-motor-position response using variable driven-clutch RPM test data.*

The engine holds near 3000 RPM only while driven-clutch RPM is between approximately 1355 and 4000 RPM. Outside that range, the gear-ratio limits (0.75 to 2.21) determine engine speed. Engine speed peaks at 4460 RPM at \(t=10.4\) seconds. The dip to approximately 2700 RPM near \(t=25\) seconds is the PD controller's steady-state offset.

The commanded motor position reaches its \(\pm0.45\)-inch limits whenever 3000 RPM is outside the achievable range:

- Low gear before approximately \(t=1\) second and after approximately \(t=54\) seconds.
- High gear from approximately 3–14 seconds and 30–42 seconds.
- Near \(t=25\) seconds, the actuator reaches only about \(-0.34\) inches, leaving the engine near 2700 RPM.

### PD Controller Takeaways

- **Startup at constant driven RPM:** PD meets every specification, reaching \(\pm50\) RPM in 0.303 seconds with zero steady-state error and no overshoot. The motor is saturated for the first 0.149 seconds.
- **Derivative action slows large startups:** With \(K_D=0\), the engine reaches \(\pm50\) RPM in 0.171 seconds, essentially the 0.170-second physical limit. Derivative action pulls the motor off its limit early; its damping is more useful for small, sudden disturbances.
- **Hardware limits define the feasible range:** The 0.75–2.21 gear-ratio range can hold 3000 RPM only while driven RPM is between 1355 and 4000. Outside this window, the response is set by the hardware, and every controller gives the same result.
- **PD has a fixed-bias offset:** Its fixed bias is exact only at 3000 driven RPM, so it remains within \(\pm50\) RPM only for driven RPM of approximately 2530–3660. Near \(t=25\) seconds, it sits about 300 RPM low. An integrator (PI or PID) should remove this offset.

---

## PI Controller

The PI control law is

\[
u(t)=u_P(t)+u_I(t)
=K_Pe(t)+K_I\int_0^t e(\tau)\,d\tau
\]

The controller transfer function is

\[
C(s)=K_P+\frac{K_I}{s}
=\frac{sK_P+K_I}{s}
\]

For the first-order plant

\[
G(s)=\frac{1}{0.1s+1}
\]

the closed-loop transfer function from reference to output is

\[
\frac{Y(s)}{R(s)}
=
\frac{(sK_P+K_I)G(s)}
{s+(sK_P+K_I)G(s)}
\]

Substituting the plant and simplifying gives

\[
\frac{Y(s)}{R(s)}
=
\frac{K_Ps+10K_I}
{s^2+10(1+K_P)s+10K_I}
\]

Comparing the denominator with the standard second-order form,

\[
s^2+2\zeta\omega_n s+\omega_n^2
\]

gives

\[
\omega_n^2=10K_I,
\qquad
2\zeta\omega_n=10(1+K_P)
\]

These relationships allow us to choose \(K_P\) and \(K_I\) to meet the desired performance metrics.

### Settling-Time Requirement

For a second-order system, the 2% settling-time approximation is

\[
t_s\approx\frac{4}{\zeta\omega_n}
\]

Requiring \(t_s<0.5\) seconds gives

\[
\frac{4}{\zeta\omega_n}<0.5
\]

\[
2\zeta\omega_n>16
\]

Using \(2\zeta\omega_n=10(1+K_P)\),

\[
10(1+K_P)>16
\]

\[
\boxed{K_P>0.6}
\]

### Maximum-Overshoot Requirement

The desired maximum overshoot of 200 RPM corresponds to

\[
M_O=\frac{200}{3000}(100\%)=6.67\%
\]

For a second-order system,

\[
100\exp\left(\frac{-\pi\zeta}{\sqrt{1-\zeta^2}}\right)<6.67
\]

Solving gives

\[
\zeta^2>0.4262
\]

\[
\boxed{\zeta>0.6528}
\]

Combining this with the settling-time requirement,

\[
\omega_n>\frac{16}{2\zeta}
\]

\[
\boxed{\omega_n>12.25}
\]

Finally, using \(\omega_n^2=10K_I\),

\[
10K_I>(12.25)^2
\]

\[
\boxed{K_I>15.02}
\]

### PI Simulation Results

![PI controller response plots](/assets/images/pi-response.png)

*Figure 5. PI response at constant driven-clutch RPM and with variable driven-clutch RPM.*

The constant-speed test reaches 3050 RPM in **0.284 seconds**. With variable driven-clutch RPM, the controller holds engine speed to within approximately **20 RPM when the actuator is not saturated**.

---

## PID Controller

Let:

- \(x\) be actuator position.
- \(u\) be commanded actuator position.
- \(w\) be driven-clutch speed.
- \(y\) be engine speed.

The PID design uses the first-order actuator model with a time constant of 0.1 seconds:

\[
A=-10,\qquad B=10,\qquad C=1,\qquad D=0
\]

The actuator and gear-ratio equations are

\[
0.100\dot{x}+x=u
\]

\[
y=w(1.482-1.627x)
\]

At the nominal driven-clutch speed of 3000 RPM, the engine reaches the 3000 RPM target at a gear ratio of 1. The corresponding actuator position is the feedforward bias \(x_b\). At fixed clutch speed, increasing actuator position lowers engine speed, so the controller uses \(e=y-r\) with positive gains.

\[
x_b=\frac{1.482-1}{1.627}
=0.296251\ \mathrm{in}
\]

The linearized plant is

\[
\frac{\Delta Y(s)}{\Delta U(s)}
=
\frac{-4881}{0.100s+1}
\]

### PID Controller Design

The controller output \(v\) is a correction to the bias. The proportional term responds to current error, the integral term removes steady-state error when the target is reachable, and the derivative term responds to changes in error. A first-order filter keeps the derivative gain finite at high frequency.

\[
C(s)=\frac{V(s)}{E(s)}
=K_P+\frac{K_I}{s}+\frac{K_DNs}{s+N}
\]

Let \(g=4881\ \mathrm{RPM/in}\) be the magnitude of the nominal plant gain and \(\tau=0.100\) seconds. In the unsaturated loop, substituting

\[
\Delta U=C(s)(\Delta Y-\Delta R)
\]

into the plant gives the characteristic equation

\[
1+\frac{gC(s)}{\tau s+1}=0
\]

Clearing denominators gives

\[
\begin{aligned}
D(s)={}&\tau s^3\\
&+[1+\tau N+g(K_P+NK_D)]s^2\\
&+[N+g(NK_P+K_I)]s+gNK_I
\end{aligned}
\]

We choose \(N=50\ \mathrm{s^{-1}}\), corresponding to a filter time constant of 0.02 seconds. The target poles are \(-15\), \(-25\), and \(-75\ \mathrm{s^{-1}}\). A single mode at \(-15\ \mathrm{s^{-1}}\) would decay from the startup error of 3642 RPM to 50 RPM in approximately 0.286 seconds. This estimate guides the pole selection; the actual settling time and overshoot are checked in the saturated simulation.

The desired characteristic polynomial is

\[
\begin{aligned}
D^*(s)
&=(s+15)(s+25)(s+75)\\
&=s^3+115s^2+3375s+28125
\end{aligned}
\]

The leading coefficient of \(D(s)\) is \(\tau\), so we match \(D(s)\) to \(\tau\) times the desired monic polynomial. The constant term gives the integral gain, while the coefficients of \(s\) and \(s^2\) give the proportional and derivative gains, respectively.

\[
K_I=\frac{\tau(28125)}{gN}
=1.15243\times10^{-2}\ 
\frac{\mathrm{in}}{\mathrm{RPM}\cdot\mathrm{s}}
\]

\[
K_P=\frac{\tau(3375-N-gK_I)}{gN}
=9.47552\times10^{-4}\ 
\frac{\mathrm{in}}{\mathrm{RPM}}
\]

\[
K_D=\frac{\tau(115)-1-\tau N-gK_P}{gN}
=3.58533\times10^{-6}\ 
\frac{\mathrm{in}\cdot\mathrm{s}}{\mathrm{RPM}}
\]

### PID Response to Recorded Driven-Clutch Speed

![Recorded driven-clutch speed and simulated PID engine-speed response](/assets/images/pid-response.png)

*Figure 6. Recorded driven-clutch speed (top) and simulated engine speed under PID control (bottom). The shaded band indicates the 2950–3050 RPM engine-speed tolerance.*

We evaluate the PID controller in Simulink by replaying the corrected Cornell Baja driven-clutch speed recording. The file contains 6,313 samples at 0.01-second intervals over 63.12 seconds. We linearly interpolate the recorded input and hold the engine-speed reference at 3000 RPM. The actuator starts at its maximum gear ratio because the recorded clutch speed begins near zero.

The simulated engine speed stays within the 2950–3050 RPM tolerance band for **46.7% of all samples**. The recorded clutch speed ranges from 3.6 to 5951 RPM. Given the modeled CVT ratio limits, the engine tolerance band is reachable only at clutch speeds of approximately 1332–4067 RPM. At the recorded peak of 5951 RPM, even the minimum CVT ratio corresponds to an engine speed of approximately 4462 RPM.

Within the feasible clutch-speed range, the PID controller holds the simulated engine within tolerance for **97.7% of samples**, with an RMS tracking error of **18.3 RPM**. The largest absolute error in that range is 107.2 RPM at 1.38 seconds, when the simulated engine reaches 3107.2 RPM. The linear actuator displacement limits account for most out-of-band samples, while the peak error shows that the controller also exceeds the tolerance during a transient when the band is reachable.

---

## Results and Controller Selection

As expected, the engine goes into overdrive at the highest recorded secondary speeds because the ratio was chosen to balance CVT efficiency and engine efficiency. This is seen when engine RPM rises above the power band because the motor is saturated.

The PI controller is marginally better than the PID and PD controllers in how quickly it brings the engine to the power band under constant vehicle speed, reaching the target in approximately **0.28 seconds**. When the vehicle accelerates and decelerates, the PI controller also responds faster than the PID controller and exhibits less variation.

**For this system, we would choose a PI controller for preliminary physical testing.**

## References

[1] T. F. Chen, D. W. Lee, and C. K. Sung, “An experimental study on transmission efficiency of a rubber V-belt CVT,” *Mechanism and Machine Theory*, vol. 33, no. 4, pp. 351–363, 1998.
