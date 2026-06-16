# Global Layoffs & Tech Transition Analysis 

## Project Overview
This project provides a comprehensive data-driven investigation into global employment shifts, tracking corporate and tech industry layoffs from 2020 through recent years. The core focus of this analysis was to uncover the primary macroeconomic catalysts accelerating modern corporate downsizings and workforce restructuring.

### Key Findings
* **The AI Displacement Factor**: The defining insight of this analysis indicates that a substantial driver behind recent macroscopic layoffs is structural automation. Companies are aggressively pivoting their operational workflows away from traditional roles to integrate cutting-edge Artificial Intelligence (AI) systems.
* **Full Corporate Shutdowns**: Beyond standard workforce downsizing, the data reveals a critical subset of severe distress where a small percentage of companies completely terminated operations, laying off 100% of their personnel.

---

## Dataset Architecture
The primary dataset (`layoffs.csv`) captures corporate financial standing and layoff magnitudes across nine distinct dimensions:

* `company`: Name of the organization.
* `location`: Primary regional hub or metropolitan area.
* `industry`: Sector/Vertical (e.g., Crypto, Retail, Healthcare, Support).
* `total_laid_off`: Absolute number of employees affected.
* `percentage_laid_off`: Proportion of the workforce let go (where `1` signifies a total shutdown).
* `date`: Official announcement timestamp.
* `stage`: Corporate funding lifecycle stage (e.g., Seed, Series A/B, Post-IPO, Acquired).
* `country`: Country of operation.
* `funds_raised_millions`: Total venture capital or public funding backing (Millions USD).

---

## Analytical Highlights & SQL Queries

1. Identifying the Complete Closures (100% Workforce Reduction)
   
To isolate the small percentage of companies that completely shut down, the following filter can be applied:
```sql
SELECT company, industry, country, funds_raised_millions
FROM layoffs
WHERE percentage_laid_off = 1
ORDER BY funds_raised_millions DESC,

---

2. Industry-Specific Vulnerabilities

Tracking the exact sectors transitioning rapidly to automated workloads or facing high volatility:

SELECT industry, SUM(total_laid_off) AS total_affected
FROM layoffs
WHERE total_laid_off IS NOT NULL
GROUP BY industry
ORDER BY total_affected DESC;

