# OpenROAD Setup and Installation

## What is OpenROAD?

OpenROAD is an open-source tool that helps you take a digital circuit design from RTL (Register Transfer Level) to GDSII (final chip layout). This means it automatically performs synthesis, placement, routing, and timing closure — all the major steps that convert your Verilog code into an actual chip layout ready for fabrication.

---

## Why is OpenROAD needed?

Traditionally, integrated circuit (IC) design requires expensive, proprietary EDA tools such as Synopsys, Cadence, and Mentor. These tools are closed-source and cost hundreds of thousands of dollars per license, making chip design inaccessible to students, researchers, and small startups.

OpenROAD was created to solve this problem. Its goals are to make chip design:

- Affordable – open-source and free to use
- Accessible – available to anyone interested in silicon design
- Automated – a “No-Human-In-Loop” (NHIL) 24-hour RTL-to-GDS flow (It means OpenROAD can automatically generate a complete, manufacturable chip layout from the input Verilog design — with no manual intervention — in roughly 24 hours.)
- Fast for innovation – allows rapid design exploration and iteration

---

## Setup and Installation

The commands required for the setup (prerequisites) and installation of OpenROAD

```bash
# 1. Clone repo with submodules
git clone --recursive https://github.com/The-OpenROAD-Project/OpenROAD-flow-scripts
cd OpenROAD-flow-scripts

# 2. Install dependencies
sudo ./setup.sh

# 3. Build OpenROAD
./build_openroad.sh --local

# 4. Load environment
source ./env.sh

# 5. Verify installation
yosys -help
openroad -help

# 6. Run flow for default gcd design
cd flow
make

# 7. View layout
make gui_final
```

<details>
  <summary> Detailed explanation of the above commands </summary>


</details>
