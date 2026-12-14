# Parameters of Multi-Market Bilevel Bidding

This repository provides the case study data and model parameters
for the paper entitled “Strategic Bidding of a Wind–PV–Thermal–Storage
Aggregator in Joint Energy and Ancillary Service Markets.”

The case studies are conducted on a modified IEEE 30-bus system
considering energy, regulation-up, regulation-down, and contingency
reserve markets.

## Data Files

- **MBB_S1.xlsx** — Base scenario, including system settings,
  resource parameters, hourly forecasts, unit commitment schedules,
  market parameters, and algorithm settings.

- **MBB_S2.xlsx** — Higher renewable penetration scenario, including
  updated renewable capacities, unit commitment schedules, and
  regulation requirements.

In S2, the installed wind and PV capacities and their corresponding
hourly forecasts are increased by 20% relative to S1. All other
parameters remain unchanged unless otherwise specified.

## Test System

The network is based on the standard MATPOWER case30 system,
with modifications specified in MBB_S1.xlsx.
