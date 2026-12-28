# Shuyang Lei 雷书阳 · Robotics & computer vision

[**Interactive portfolio**](https://sunknight0328.github.io/) · [中文主页](https://sunknight0328.github.io/?lang=zh) · Available for full-time roles from October 2027

I’m an MPhil student in Energy Technologies at the University of Cambridge. I’m interested in how robots can learn new movements with limited onboard computing power. I work with Python, C++ and C# on motion control, computer vision and model evaluation.

## [MotorBrain](https://github.com/Sunknight0328/motorbrain) · Two-joint arm control

Can a controller skip calculations and still choose the same action? In my original MuJoCo project, conditional scoring matched the full controller across **24,320 trials**. In the main experiment it cut controller CPU time by **6.36%** against a streamlined baseline with the same storage layout.

[![Independent MuJoCo demo. A two-joint arm reduces its tip error from 557.3 to 23.9 mm in eight decisions.](https://raw.githubusercontent.com/Sunknight0328/motorbrain/main/replay.gif)](https://sunknight0328.github.io/#arm)

The replay comes from a separate, AI-assisted simulation with synthetic inputs. [Compare four decisions in your browser](https://sunknight0328.github.io/#arm) or [run the simulation](https://github.com/Sunknight0328/motorbrain/blob/main/mujoco_demo.py).

## Applied machine learning

| Project | Experiment and outcome |
| --- | --- |
| [FreshGuard](https://github.com/Sunknight0328/FreshGuard_v22) | I compared four ways to recognize receipts and groceries. The Android app combines multimodal recognition with [manual review](https://sunknight0328.github.io/#food). |
| [Heating fault detection](https://github.com/Sunknight0328/heating-fault-lab) | Four room-only methods missed all 12 stuck-open valve events in a public-data pilot. A coil model caught five, with 6.25 new alarms per 100 reference hours. [Adjust a threshold on synthetic data](https://sunknight0328.github.io/#heat). |
| [Edit Strength](https://github.com/Sunknight0328/edit-strength) | Across 750 measurements, a risk-based rule reduced semantic violations from 3.60% to 0.67% versus a matched random baseline. Background error increased slightly, so the rule missed its joint target. [Inspect the paired bootstrap](https://github.com/Sunknight0328/edit-strength/blob/main/holdout_eval.py). |
| [Vision Shortcuts](https://github.com/Sunknight0328/vision-shortcuts) | This new AI-assisted demo changes only the background to reveal a shortcut. Training on all three backgrounds reduced the share of objects whose prediction changed from 100% to 1.5% across [five synthetic runs](https://github.com/Sunknight0328/vision-shortcuts/blob/main/results.json). |
| [Arena Lab](https://github.com/Sunknight0328/arena-lab) | A NumPy policy learns from a C# simulator. In one run, searching the final layer increased wins from 365 to 422 on the same [600 held-out matches](https://github.com/Sunknight0328/arena-lab/blob/main/run.py). |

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

Project READMEs document reproduction steps, limitations and where AI tools assisted development.
