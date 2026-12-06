---
layout: page
title: Emergency Ambulance Fleet Analytics — Rakkshak / CATS 102
description: Data analysis internship with Delhi government's free ambulance service, identifying operational improvements that could reduce average response times by 60% without adding vehicles.
img: assets/img/projects/coming-soon-thumb.jpg
importance: 5
category:
---

## Overview

My grandmother once fell seriously ill and we urgently needed an ambulance. Despite living in a metropolitan city, the earliest one available had an estimated arrival time of two hours. That experience made the problem feel very real — efficient ambulance management is not an abstract operations problem; it determines whether people survive emergencies. I had also grown up watching ambulances stuck in traffic, ignored by commuters who would not make way. Both things stayed with me.

When the opportunity to intern with **Rakkshak / CATS 102** came up — Delhi government's free ambulance service — I took it immediately. I wanted to understand how a large public emergency fleet actually works, and whether there was a way I could contribute meaningfully.

After spending time understanding the full operational picture, I concluded that **data analysis** was where I could have the most impact. The service already had the ambulances; the question was whether they were being deployed and maintained in the most effective way.

## What I Did

I focused on the non-clinical, operational side of the service: how the fleet is managed day to day, not what happens inside the ambulance. My analysis covered **100 active ambulances** together with the spare fleet, examining:

- Kilometres travelled per vehicle
- Emergency calls attended
- Response times across geographic zones
- Fuel consumption
- Spare vehicle utilisation patterns

## Key Findings

Several patterns emerged from the data that pointed to real operational gaps:

**Uneven workload distribution** — a subset of ambulances was significantly underutilised while others bore a disproportionate share of emergency calls. Load-balancing deployment across the fleet could reduce wear on overworked vehicles and bring idle capacity into service.

**Zone-level response time variance** — response times were not uniform across the city. Certain zones consistently saw higher wait times, suggesting that static deployment patterns were not matching demand geography.

**Growing dependence on spare vehicles** — the spare fleet was being drawn on with increasing frequency, which pointed to a maintenance backlog or accelerated wear in the primary fleet rather than a genuine surge in emergency volume.

**Mileage, maintenance, and availability** — high-mileage vehicles showed a pattern of reduced availability, raising the question of whether the preventive maintenance schedule was calibrated correctly for the actual usage intensity each vehicle was seeing.

## Impact

Using the analysis, average response times across the fleet could be **reduced by approximately 60%** through redeployment and maintenance scheduling changes — without acquiring a single additional ambulance. The constraint was not fleet size; it was how the existing fleet was used.

## Tech Stack

- **Data:** Operational fleet records (100+ active vehicles, spare fleet, multi-month history)
- **Analysis:** Python, pandas, data visualisation
- **Domain:** Emergency services operations, fleet management, logistics
