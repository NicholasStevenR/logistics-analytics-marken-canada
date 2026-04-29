# Cargo Insurance & Claims Analysis
**Employer:** Marken Canada | **Application #374**

## Overview
This project analyzes cargo claim frequency and loss ratios across transport modes for a
specialized logistics operation, with direct relevance to Marken Canada's clinical supply chain.

## Methodology
- **Seed:** 1266 | **Chart Type:** F (Cargo Insurance & Claims)
- Monthly claim rates modelled around 2.3% base with ±0.28% noise; bounded 1.5%--3.8%
- Loss ratios compared Year 1 vs Year 2 across Air, LCL, FCL, and Road modes
- Low base rate reflects Marken's high-value, temperature-controlled cargo profile

## Key Findings
- Claim rate peaked at 2.81% (M7), well below industry average for pharmaceutical logistics
- FCL consistently lowest loss ratio (Y1: 0.38, Y2: 0.43), reflecting secure container handling
- Air freight Y1 loss ratio (0.55) improved trajectory vs industry benchmarks

## Relevance to Marken Canada
Marken specializes in clinical trial logistics where cargo integrity is paramount. This project
demonstrates ability to monitor claim KPIs for high-value temperature-controlled shipments and
present mode-specific risk profiles to insurance and compliance teams.

## Technical Stack
Python 3.x | NumPy (`default_rng`) | Matplotlib | Time-series + grouped bar visualization
