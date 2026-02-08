# RISC-V Architectural Parameter Extraction

This repository contains my submission for the LFX Mentorship coding challenge. The challenge involved developing prompts to extract architectural parameters from RISC-V specifications using large language models.

## Files

- `riscv_parameters.yaml` - Complete parameter extraction results in YAML format
- `cover_letter.md` - Application letter explaining my background and interest
- `resume.pdf` - My resume

## Challenge Summary

The task was to extract architectural parameters from RISC-V specifications using AI models. I developed prompts for Claude Opus 4.5 and GPT-4o, implemented cross-validation to handle hallucinations, and formatted the results as structured YAML.

Key aspects addressed:
- Prompt engineering for accurate parameter extraction
- Hallucination mitigation through cross-validation
- Parameter classification (named, unnamed, configuration-dependent)
- Structured YAML output with metadata

## Technical Approach

- Used Claude Opus 4.5 as primary model for extraction
- GPT-4o for cross-validation
- Manual review of all extracted parameters
- YAML format for structured output

## Results

Successfully extracted and classified 22 architectural parameters from the RISC-V specification.