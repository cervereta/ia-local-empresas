# hardware-gpu Specification

## Purpose
Document hardware GPU options for local AI: consumer GPUs (RTX series), data center GPUs (A100, H100, H200, B200), VRAM requirements by model size, and the RTX 4090 vs A100 vs H100 decision matrix.

## Requirements

### Requirement: Consumer GPU table
The page SHALL display a comparison of consumer GPUs (RTX 3090, 4090, 5090, RTX PRO 6000) with VRAM, price, bandwidth, and best use case.

#### Scenario: User evaluates buying a GPU
- GIVEN a user considering local AI hardware
- WHEN they view the consumer GPU section
- THEN they see 4 GPU options with key specs
- AND the RTX 5090 is highlighted as best price/performance

### Requirement: Data center GPU reference
The page SHALL list data center GPUs (A100, H100, H200, B200) with VRAM and bandwidth for production context.

#### Scenario: User researching high-end options
- GIVEN a technical user
- WHEN they read the data center GPU section
- THEN they see the progression from A100 to B200
- AND understand these are cloud-only (no purchase price listed)

### Requirement: VRAM by model size
The page SHALL show VRAM requirements for popular models (LLaMA 3 8B/70B/405B, Mistral 7B, Mixtral 8×7B, DeepSeek V3) in FP16, 4-bit, and 8-bit.

#### Scenario: User planning which GPU they need for a specific model
- GIVEN a user knows which model they want to run
- WHEN they check the VRAM requirements table
- THEN they see the model they care about
- AND can determine if a 24GB or 80GB GPU is needed

### Requirement: RTX 4090 vs A100 vs H100 decision matrix
The page SHALL present a head-to-head comparison: VRAM, bandwidth, tokens/s, purchase price, cloud cost/hr, and ROI timeline.

#### Scenario: User deciding between buying and renting
- GIVEN a user comparing local vs cloud GPU
- WHEN they read the decision matrix
- THEN they see the RTX 4090 pays for itself in ~6 months of continuous use
- AND the H100 delivers 850 tok/s vs 132 tok/s on RTX 4090 for 7B models
