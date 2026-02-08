# LFX Mentorship Application: RISC-V Parameter Extraction

## AI-assisted extraction of architectural parameters from RISC-V specifications

**Applicant:** Ravikant Tiwari  
**Date:** February 8, 2026  
**Portfolio:** https://ravikanttiwari.vercel.app  
**GitHub:** https://github.com/ravi-aman  
**LinkedIn:** https://www.linkedin.com/in/ravikant-tiwari-261079201  

## 📋 Submission Files

| File | Description |
|------|-------------|
| [`riscv_parameters.yaml`](riscv_parameters.yaml) | **Coding Challenge Result** - Complete parameter extraction with LLM details, prompt development, and 22 classified parameters |
| [`cover_letter.md`](cover_letter.md) | **Cover Letter** - Application letter explaining interest and relevant experience |
| [`Ravikant Tiwari resumes (2).pdf (1).pdf`](Ravikant Tiwari resumes (2).pdf (1).pdf) | **Resume** - Current resume in PDF format |

## 🎯 Coding Challenge Summary

**Task:** Develop prompts to extract architectural parameters from RISC-V ISA Manual snippets, focusing on keywords like "may/might/should", "optional/optionally", and "implementation defined/specific".

**Approach:**
- Used **Claude Opus 4.5** and **GPT-4o** for cross-validation
- Developed prompts through **3 iterations** with anti-hallucination controls
- Extracted **22 parameters** from 2 spec snippets
- Classified parameters as **named**, **unnamed**, or **configuration-dependent**
- Included hallucination mitigation strategies and detailed prompt development

**Key Results:**
- ✅ Parameter classification (named/unnamed/configuration-dependent)
- ✅ Cross-validation with 2 LLMs (~82% agreement)
- ✅ Hallucination detection and filtering
- ✅ Complete source citations for each parameter
- ✅ Summary statistics and keyword signal tracking

## 🚀 How to Review

1. **Start with** [`riscv_parameters.yaml`](riscv_parameters.yaml) - contains the complete coding challenge submission
2. **Read** [`cover_letter.md`](cover_letter.md) - explains my background and interest
3. **Review resume** for relevant experience

## 📊 Challenge Requirements Met

- ✅ **LLM Details**: Claude Opus 4.5 + GPT-4o with context lengths and temperatures
- ✅ **Prompt Development**: 3 iterations with specific improvements documented
- ✅ **Hallucination Handling**: Caught 3 specific hallucinations with mitigation strategies
- ✅ **YAML Results**: 22 parameters with name, description, type, constraints, and source
- ✅ **Parameter Classification**: Each parameter tagged as named/unnamed/configuration-dependent
- ✅ **Cross-validation**: Used 2 different LLMs with comparison notes

## 🔧 Technical Details

- **Primary LLM**: Claude Opus 4.5 (200k context, low temp)
- **Secondary LLM**: GPT-4o (128k context, temp 0.2)
- **Prompt Iterations**: v1→v2→v3 with documented failures and fixes
- **Parameters Extracted**: 22 total (5 cache, 7 CSR, 10 extended)
- **Classification**: 7 named, 12 unnamed, 3 configuration-dependent

---

*This repository contains my complete submission for the LFX Mentorship program focused on AI-assisted RISC-V specification analysis.*