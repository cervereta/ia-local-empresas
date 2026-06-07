# gpu-cloud-pymes Specification

## Purpose
Document GPU cloud options for SMEs and startups: RunPod pricing, Vast.ai marketplace, cost comparisons for specific AI tasks, and the hybrid strategy for small-to-medium organizations.

## Requirements

### Requirement: RunPod pricing table
The page SHALL display RunPod spot and on-demand pricing for GPUs from RTX 3090 to B200.

#### Scenario: SME user checks RunPod GPU prices
- GIVEN the user is on the landing page
- WHEN they scroll to the RunPod section
- THEN they see a table with 10+ GPU models
- AND each row shows VRAM, spot/hr, on-demand/hr, and monthly/annual projections

### Requirement: Task-based cost comparison
The page SHALL show real cost examples: fine-tuning a 7B model (LoRA, 100K examples) and continuous inference (5M tokens/day, 70B model).

#### Scenario: User wants to estimate project costs
- GIVEN a potential user is evaluating GPU cloud costs
- WHEN they read the cost comparison section
- THEN they see concrete task examples with GPU model, hours, and total cost
- AND the comparison shows H100 spot is often cheaper than A100 despite higher hourly rate

### Requirement: Vast.ai marketplace overview
The page SHALL describe Vast.ai's P2P marketplace: 50-80% cheaper, 40+ datacenters, 68+ GPU types, per-second billing.

#### Scenario: Cost-conscious user explores Vast.ai
- GIVEN a startup or student user
- WHEN they read the Vast.ai section
- THEN they understand the marketplace model
- AND they see the key differentiators vs traditional cloud

### Requirement: SME advantages summary
The page SHALL highlight why RunPod/Vast.ai work for SMEs: 3-8x lower cost, 2-5 min provisioning, Docker support, free credits, serverless pricing.

#### Scenario: SME decision-maker evaluates options
- GIVEN an SME user comparing cloud providers
- WHEN they review the advantages list
- THEN they see quantified benefits (cost multiples, provisioning time)
- AND the information is actionable for their procurement decision
