# Control Systems Playground

An interactive PID tuning simulator that runs in the browser. Drag the gains and watch the closed-loop step response change in real time.

**Live demo:** https://pronto6ix.github.io/Control-Systems-Playground/

## What it does

- Simulates a PID controller regulating either a first-order lag or an underdamped second-order plant
- Plots the step response and the control effort (controller output) on separate graphs
- Calculates rise time, overshoot, settling time, and steady-state error live as you tune
- Models actuator saturation with a toggleable anti-windup scheme, so you can see integral windup happen
- Works on desktop and mobile, with light and dark themes

## Why it's useful

PID tuning is hard to learn from equations alone. Seeing the effect of each gain immediately builds the intuition that textbooks struggle to give:

- **P** speeds up the response but leaves a steady-state error
- **I** removes that error but can cause overshoot and oscillation
- **D** adds damping, which matters most on plants that ring
- **Saturation** shows why real controllers need anti-windup, and what happens when they don't have it

## How it works

- The plant is simulated with Euler integration at a fixed 10 ms step (semi-implicit for the second-order plant)
- The derivative acts on the measurement rather than the error, to avoid setpoint kick
- Anti-windup uses conditional integration: the integrator freezes while the output is saturated
- Everything is plain HTML, CSS, and JavaScript with no frameworks or dependencies, drawn directly on a canvas

## Run it locally

Open `index.html` in any browser.

## Roadmap

- Battery charge controller plant (CC/CV charging)
- Ziegler-Nichols auto-tune
- Bode plot and frequency-domain view
