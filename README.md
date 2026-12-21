# 1099 Mileage & Per Diem Deduction Calculator

Static, zero-dependency Setay Labs utility for self-employed professionals, 1099 contractors, and sole proprietors to compare IRS Standard Mileage Rate vs. Actual Expense vehicle deductions and estimate GSA Meals & Incidental Expenses (M&IE) per diem deductions.

## Live URL
https://setaylabs.org/mileage-per-diem-deduction-calculator/

## Local Verification
```powershell
node .agents/scripts/audit_utility.mjs . --require-calc-engine
node --test .agents/tests/calc.test.mjs
node --test .agents/tests/content.test.mjs
```
