# aws-gpu-cloud Specification

## Purpose
Document the AWS GPU cloud options for large enterprises: available instances, pricing models, advantages, and when AWS is the right choice for AI workloads.

## Requirements

### Requirement: Instance catalog display
The page SHALL display a comparison table of AWS GPU instances with model, VRAM, and pricing data.

#### Scenario: User views AWS instance options
- GIVEN the user is on the landing page
- WHEN they scroll to the AWS section
- THEN they see a table with instances p4d, p4de, p5, g6, g5
- AND each row shows GPU count, VRAM, and on-demand price

### Requirement: Pricing models explanation
The page SHALL explain AWS pricing models (On-Demand, Reserved 1yr, Reserved 3yr, Spot) with discount percentages.

#### Scenario: User wants to understand AWS costs
- GIVEN the user is viewing the AWS section
- WHEN they read the pricing subsection
- THEN they see the four pricing tiers
- AND each tier shows its discount range

### Requirement: Enterprise advantages
The page SHALL list AWS enterprise advantages: compliance (SOC2, HIPAA, GDPR), global regions, EFA networking, governance tools.

#### Scenario: Enterprise decision-maker evaluates AWS
- GIVEN an enterprise user is reading the AWS section
- WHEN they review the advantages list
- THEN they see compliance certifications, region count, and governance features
- AND the information helps them justify AWS to their organization

### Requirement: Honest trade-offs
The page SHALL present AWS drawbacks honestly: 3-5x higher cost, hidden fees (EBS, data transfer, NAT Gateway), complex configuration, steep learning curve.

#### Scenario: User compares AWS vs alternatives
- GIVEN the user is evaluating AWS
- WHEN they reach the "When to use AWS" subsection
- THEN they see both the ideal use cases AND the drawbacks
- AND no metric is invented or exaggerated
