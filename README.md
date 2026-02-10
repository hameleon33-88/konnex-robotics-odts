# Outcome-Driven Table Setup (ODTS)

## Overview
This repository contains a Robotics AI model designed for the Konnex testnet.
The model focuses on outcome validation rather than predefined execution scripts.

---

## Task Input
Enter a task for the robot to perform in the simulator:

Setup the table

---

## Model Philosophy
The robot evaluates task success based on measurable criteria.
If criteria are not met, corrective actions are automatically applied.

---

## Success Criteria
- Table surface is clear of unrelated objects
- Plates are placed flat and centered
- Cutlery is aligned relative to plates
- Objects are evenly spaced
- No overlaps or unstable placements

---

## Execution Workflow

### 1. Environment Scan
- Detect table boundaries
- Identify objects and classify them

### 2. Goal Evaluation
- Compare current state with success criteria
- Identify missing or misaligned elements

### 3. Action Selection
- Choose minimal corrective action
- Prioritize actions that increase task completion score

### 4. Validation Loop
- Re-scan environment after each action
- Repeat until all criteria are satisfied

---

## AI Miner Onboarding (Optional)
This model supports AI mining evaluation through:
- Deterministic validation logic
- Repeatable correction cycles
- Transparent success conditions

---

## Submission
Send the link to this repository for review to join the Konnex testnet AI mining network.
