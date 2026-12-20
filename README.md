# Aerospace Equity Research: Safran vs Rolls-Royce

## Overview

An individual equity research project comparing Safran SA (EPA: SAF) and Rolls-Royce Holdings plc (LSE: RR.), examining their business models, competitive positioning, financial performance and intrinsic valuations within the aerospace and defence industry.

The project follows the CFA Institute's equity research report guidance, comprising a one-page investment memo supported by a detailed appendix and Excel-based financial models.

**Valuation date:** 7 December 2026

## Project Deliverables

- [Equity Research Report and Appendix](report/SAF_vs_RR_report.pdf)
- [Financial Analysis Workbook](models/Financial_Analysis.xlsx)
- [DCF Valuation Workbook](models/DCF_Valuation.xlsx)
- [LaTeX Source Files](latex/)

## Investment Thesis

The analysis identifies Safran as the relatively more attractive investment, although neither company offers sufficient upside under the base-case valuation.

- **Aftermarket economics:** Safran's established CFM56 spare parts business and expanding LEAP engine installed base support long-term aftermarket demand, although the transition towards comprehensive servicing contracts introduces additional maintenance cost exposure.
- **Margin expansion:** Safran's Aircraft Interiors recovery and growing LEAP aftermarket activity provide potential sources of further profitability improvements.
- **Valuation premium:** Rolls-Royce has demonstrated significant improvements in profitability and cash generation following its turnaround. However, its higher valuation multiples imply more demanding expectations for future performance.

## Valuation Results

| Metric | Safran | Rolls-Royce |
|---|---:|---:|
| FY2027E EV/EBIT | 18.29x | 21.45x |
| WACC | 7.25% | 10.90% |
| Terminal growth rate | 2.50% | 2.50% |
| Base-case intrinsic value | €274.47 | £6.05 |
| Implied upside / downside | -10.9% | -56.0% |

These estimates reflect the model assumptions and market conditions at the valuation date, rather than current investment recommendations.

## Research Methodology

### Fundamental Analysis

- Business segment and aftermarket revenue analysis
- Industry structure, competitive advantages and barriers to entry
- Historical financial analysis spanning FY2021–FY2025
- Assessment of profitability, operating leverage, cash conversion and capital efficiency

### Valuation

- Five-year discounted cash flow (DCF) model using free cash flow to the firm (FCFF)
- Weighted average cost of capital (WACC) estimation using CAPM
- Forward EV/EBIT comparison
- Bear, base and bull scenario analysis
- Sensitivity analysis across WACC and terminal growth assumptions

## Repository Structure

```text
Aerospace-Equity-Research/
├── report/
│   └── SAF_vs_RR_report.pdf
├── models/
│   ├── Financial_Analysis.xlsx
│   └── DCF_Valuation.xlsx
├── latex/
│   ├── main.tex
│   ├── preamble.tex
│   ├── appendix.tex
│   └── references.bib
├── .gitignore
└── README.md
```

## Data Sources and Limitations

The research draws on company annual reports, investor presentations, industry publications and selected S&P Capital IQ financial and market data.

Original licensed data exports are excluded from this repository. The published workbooks focus on calculated financial metrics, valuation methodology and model outputs.

AI tools were used to assist with research, financial modelling, calculation checks and report preparation.

This project was undertaken for educational purposes only.