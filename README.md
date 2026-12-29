# Shuyang Lei 雷书阳 · Robotics & computer vision

[**Interactive portfolio**](https://sunknight0328.github.io/) · [中文主页](https://sunknight0328.github.io/?lang=zh) · Available for full-time roles from October 2027

I’m an MPhil student in Energy Technologies at the University of Cambridge. I work on robot control, computer vision and applied machine learning. I use simulation and paired experiments to check whether a change still works when the target, sensor or background changes.

## [MotorBrain](https://github.com/Sunknight0328/motorbrain) · Two problems in arm control

**Can the controller do less work without changing its decisions?** In my original MuJoCo project, conditional scoring matched the exhaustive controller on **24,320 simulated trials**. In the 10,240-trial main experiment, controller CPU time fell **6.36%** against a baseline with the same storage layout.

**Why does the arm stop just short of a target?** In a separate public simulation, reducing the velocity step inside 100 mm of a goal raised successful reaches from **41 to 93 out of 96**. Three cases still timed out before the arm reached the refinement zone. [Change the obstacle layout](https://sunknight0328.github.io/#arm) · [Inspect all 96 pairs](https://github.com/Sunknight0328/motorbrain/blob/main/reaches.csv)

[![Single MuJoCo demonstration of a two-joint arm reaching a target in eight decisions](https://raw.githubusercontent.com/Sunknight0328/motorbrain/main/replay.gif)](https://sunknight0328.github.io/#arm)

## From model evaluation to an Android app

| Project | What changed | Check the result |
| --- | --- | --- |
| [FreshGuard](https://github.com/Sunknight0328/FreshGuard_v22) | I compared four recognition approaches and built a review step for a multimodal inventory app. A follow-up fix removed 65 mismatches across 703 unambiguous dictionary terms. This tests text rules only. | [Try the examples](https://sunknight0328.github.io/#food) · [Tests](https://github.com/Sunknight0328/FreshGuard_v22/blob/master/tests/category-check.mjs) |
| [Edit Strength](https://github.com/Sunknight0328/edit-strength) | At a fixed edit budget, semantic violations fell from **3.60% to 0.67%** versus matched random selection. Background error rose slightly, so the rule missed its joint target. | [Explore the distribution](https://sunknight0328.github.io/#edit) · [Exact counts](https://github.com/Sunknight0328/edit-strength/blob/main/allocation.json) |
| [Vision Shortcuts](https://github.com/Sunknight0328/vision-shortcuts) | With 1,080 synthetic training images per method, pairing cut prediction changes across familiar backgrounds from **7.92% to 0.83%**. The benefit disappeared on a new texture. | [Switch backgrounds](https://sunknight0328.github.io/#shift) · [Five runs](https://github.com/Sunknight0328/vision-shortcuts/blob/main/ablation.json) |
| [Heating Fault Lab](https://github.com/Sunknight0328/heating-fault-lab) | In 100 synthetic runs, correcting a fixed sensor bias cut off-event alarms from **1,096 to 16**. If the same bias arrived later, the correction added 53 alarms. | [Change the timing](https://sunknight0328.github.io/#heat) · [Data](https://github.com/Sunknight0328/heating-fault-lab/blob/main/stress.csv) |
| [Arena Lab](https://github.com/Sunknight0328/arena-lab) | Final-layer search improved a cloned policy in **five of five runs** against fixed scripted opponents. Mean win rate rose from **57.73% to 70.27%** on a shared simulation schedule. | [Choose an opponent](https://sunknight0328.github.io/#arena) · [Paired matches](https://github.com/Sunknight0328/arena-lab/blob/main/pairs.csv) |

The public follow-up studies and regression tests were built with AI assistance. Each repository distinguishes the original work from later simulations or analyses and documents where the results stop applying.

## Vision and control in practice

- **Raspberry Pi vehicle.** I used C++ and OpenCV to detect traffic signals and signs, locate a ball and a goal, and steer the vehicle to kick the ball. [View the alignment example](https://sunknight0328.github.io/#car).
- **PCB inspection internship.** I cleaned and labelled board images and checked misclassified components against annotations. [Compare component boxes](https://sunknight0328.github.io/#pcb).
- **Agricultural UAV internship.** I integrated a Pixhawk controller and completed flight tests. I also analysed crop images offline with OpenCV. [Inspect the segmentation example](https://sunknight0328.github.io/#crop).
- **Power electronics.** I investigated startup instability in a 22 kW, 150 kHz dual-active-bridge simulation in PLECS. Separately, I assembled and debugged a two-switch forward converter.

[Embedded Vision Lab](https://github.com/Sunknight0328/embedded-vision-lab) and [Converter Models](https://github.com/Sunknight0328/converter-models) illustrate these techniques with independent examples. They exclude employer files, original coursework and hardware settings.

## Further projects

- **Food inventory** · [Native Android with Room](https://github.com/Sunknight0328/Final-project_FreshGuard) · [Receipt review in Expo](https://github.com/Sunknight0328/receipt-mobile) · [FreshMaster in Next.js](https://github.com/Sunknight0328/freshmaster)
- **Modelling and simulation** · [Heat pump and inventory validation](https://github.com/Sunknight0328/energy-systems-lab) · [Offline trading and settlement](https://github.com/Sunknight0328/paper-trading-lab)

I graduated with First Class Honours in Electrical and Electronic Engineering from the University of Nottingham and served as an IET student representative.
