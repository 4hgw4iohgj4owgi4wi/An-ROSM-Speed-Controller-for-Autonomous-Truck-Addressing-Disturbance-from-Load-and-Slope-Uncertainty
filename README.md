# An-ROSM-Speed-Controller-for-Autonomous-Truck-Addressing-Disturbance-from-Load-and-Slope-Uncertainty

This is the repository for our paper:

**An ROSM Speed Controller for Autonomous Truck Addressing Disturbance from Load and Slope Uncertainty**  
Dequan Zeng, Jun Lu, Akos Odry, Luis Hernandez Santana, Zhishao Ni, Yiming Hu, Junyu Zhou, Jinwen Yang, and Huafu Fang

![Method overview](README_assets/method_overview.png)

## TL;DR

We propose a robust observer-based sliding-mode speed controller for autonomous commercial vehicles under load and slope uncertainty. The method combines a Luenberger observer with braking and driving sliding-mode control laws, and uses an arbitration module to switch the control action across flat-road, uphill, downhill, and combined-road operating conditions.

## News

- Paper is under review, code will be released soon.
- The current repository provides the manuscript files and selected figures for review.
- The complete reproducibility package is being organized, including simulation scripts, configuration files, and instructions for reproducing the main tables and figures.

## Method

The proposed ROSM controller is designed for longitudinal speed tracking under uncertain vehicle mass and road slope. It includes:

- full-condition longitudinal dynamics modeling for autonomous commercial vehicles;
- disturbance compensation through a Luenberger observer;
- separate braking and driving sliding-mode control laws;
- Lyapunov-based stability analysis;
- arbitration between braking and driving control actions.

## Benchmarking

The paper evaluates the proposed controller in eight representative scenarios:

- fixed load on flat road;
- uncertain load on flat road;
- fixed load with uncertain uphill slope;
- uncertain load with uphill slope;
- fixed load with uncertain downhill slope;
- uncertain load with downhill slope;
- fixed load on combined roads;
- uncertain load on combined roads.

The proposed method is compared with PI, RBF adaptive sliding-mode control, and RBF inverse sliding-mode control.

![Flat-road speed error bar](README_assets/flat_road_error_bar.png)

![Combined-road speed error bar](README_assets/combined_road_error_bar.png)

## Code Release Plan

The source code is being cleaned for public release. The planned release will include:

- MATLAB/Simulink and TruckSim reproduction instructions;
- controller implementation files;
- scenario configuration files;
- scripts for generating the reported comparison figures;
- instructions for reproducing the main numerical results.

## Repository Structure

```text
.
├── README.md
├── README_assets/
│   ├── method_overview.png
│   ├── flat_road_error_bar.png
│   └── combined_road_error_bar.png
├── graphics/
├── media/
├── manuscript_ieee.tex
├── manuscript_ieee.pdf
└── build_ieee_latex.py
```

## Citation

If you find this work helpful for your research, please consider citing:

```bibtex
@misc{zeng2026rosm,
  title={An ROSM Speed Controller for Autonomous Truck Addressing Disturbance from Load and Slope Uncertainty},
  author={Zeng, Dequan and Lu, Jun and Odry, Akos and Hernandez Santana, Luis and Ni, Zhishao and Hu, Yiming and Zhou, Junyu and Yang, Jinwen and Fang, Huafu},
  year={2026},
  note={Under review}
}
```

## Contact

For questions about the paper or code release, please contact Dequan Zeng: `zdq1610849@126.com`.
