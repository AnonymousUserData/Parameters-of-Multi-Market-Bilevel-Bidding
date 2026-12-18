# Parameters of Multi-Market Bilevel Bidding

This repository provides the case study data, model parameters,
and supplementary proof for the paper entitled “Strategic Bidding
of a Wind-PV-Thermal-Storage Aggregator in Energy and Ancillary
Service Markets.”

The case studies are conducted on a modified IEEE 30-bus system
considering energy, regulation-up, regulation-down, and contingency
reserve markets.

## Supplementary Proof

- **[Joint_Optimality_Proof.pdf](./Joint_Optimality_Proof.pdf)** — Proof that,
  for a fixed admissible bidding strategy and given initial operating
  conditions, the sequential pricing LP and dispatch QP in (19) and (20)
  attain the joint maximum in (18). The document also provides the
  detailed operating constraints and the dual formulation of the
  market-clearing LP.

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

S3 uses the wind and PV capacities and hourly forecasts of S2
while retaining the unit commitment schedule, initial operating
states, and terminal storage energy targets of S1. Regulation
requirements are calculated according to (12) in all three scenarios.

## Test System

The network is based on the standard MATPOWER case30 system,
with modifications specified in MBB_S1.xlsx.
