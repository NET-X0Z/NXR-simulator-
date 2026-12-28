# NXR Network Simulator

Browser-based educational network lab for LAN, routing, and FTTH.

## Current version: 0.1.0

Includes a responsive engineering dashboard, draggable FTTH topology, device configuration panels, online/offline controls, device inventory, event log, practice scenarios, and basic local connectivity checks.

### Topology
Customer devices (HP, computer, laptop, printer) → router → ONT → OTP/rosette → dropcore → ODP → ODC → feeder → ODF → OLT → aggregation switch → core router → BNG/BRAS → Internet.

### Run locally
Open `index.html` in a modern browser. No package installation or build step is required. For local development, run `python -m http.server 8000` and open `http://localhost:8000`.

### GitHub Pages
Repository Settings → Pages → Deploy from a branch → select `main` and `/ (root)` → Save.

### Simulation scope
Version 0.1 is a client-side educational model. Device settings and connectivity checks are simulated in the browser; this version does not connect to physical RouterOS, ONT firmware, GPON OLT equipment, or real ISP infrastructure. Protocol-accurate DHCP, DNS, VLAN, routing, PPPoE, optical budget, and fault-propagation engines are planned for later milestones.