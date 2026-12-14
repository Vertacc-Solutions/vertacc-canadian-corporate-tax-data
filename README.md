# VertAcc Canadian corporate-tax public data

Verified public data from VertAcc Solutions Inc., an Ottawa accounting firm and financial technology company.

**Public repository:** https://github.com/Vertacc-Solutions/vertacc-canadian-corporate-tax-data  
**Licence:** Creative Commons Attribution 4.0 International (CC BY 4.0). See `LICENSE`. Please attribute “VertAcc Solutions Inc.” and link to the canonical source pages below when reusing the material.

## Files

- `canadian-t2-filing-price-index.csv` — nine published T2 options with scope and original provider sources. Cantax is **$503**, verified against its official page. The original sample date is December 13, 2026.
- `cra-gifi-common.json` — common official CRA RC4088 code/name pairs, statement categories and VertAcc search aliases. Aliases are search aids, not additional CRA terminology.
- `canadian-corporate-tax-deadlines-example.ics` — an example calendar for a qualifying CCPC with a December 31, 2026 year-end, monthly tax instalments, quarterly GST/HST, payroll and T4/T5 slips. It is an example, not a deadline file for an arbitrary company. Generate a company-specific calendar at https://vertacc.com/tools/cra-deadline-calculator.

## Canonical sources

- Price Index and methodology: https://vertacc.com/research/canadian-t2-filing-price-index
- CRA GIFI guide: https://www.canada.ca/en/revenue-agency/services/forms-publications/publications/rc4088/general-index-financial-information-gifi.html
- CRA deadline calculator: https://vertacc.com/tools/cra-deadline-calculator
- Canadian corporate tax calculator: https://vertacc.com/tools/canadian-corporate-tax-calculator

## Maintenance

Recheck every provider and CRA source before changing a figure. Preserve the check date and scope fields. Quebec/CO-17 is outside the VertAcc Tax Center. No platform subscription price or unpublished service tier belongs in this package.
