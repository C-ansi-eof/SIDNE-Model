# SIDNE — Spain Industry Decarbonisation with Nuclear Energy

SIDNE compares small modular reactor and natural gas cogeneration for a representative Spanish chemical cluster. The model supplies 135 MW of electricity and 294 MW of process heat. It explores how investment, fuel prices and heat efficiency affect the carbon price at which nuclear cogeneration becomes competitive.

## Run the study

From the repository root in an Anaconda prompt on Windows:

```sh
conda env create -f PYsimul2env.yml
conda activate PYsimul
jupyter lab SMR_multilink.ipynb
```

Select the PYsimul interpreter. The environment export pins Windows builds, Python 3.11 and PyPSA 0.33.2. HiGHS is included. Start with a fresh kernel and run the imports and section 1.1 for a single annual optimization. Run the sections in order for the full study. Repeated annual solves can take considerable time.

## Reading the results

- Section 1.2 estimates a carbon shadow price from the emissions constraint. Section 2 records the first tested carbon price with installed SMR capacity above numerical tolerance. Its grid runs from 10 to 320 USD/tCO2 in steps of 10. A missing threshold can mean the grid was exhausted.
- Sections 3 and 4 vary investment and fuel costs. Section 5 computes the two-dimensional heat map at 27% thermal efficiency. Its plotting cells require the preceding results matrix.
- Section 6 includes an additional constrained solve and a separate electricity LCOE calculation. The last sweep interpolates a crossing inside the tested range. This metric uses annual generation and discounted cash flows and is distinct from the CHP shadow price.

## Inputs and provenance

| File | Role |
| --- | --- |
| ES_Price.csv | 8,760 hourly prices assigned in row order to 2023. The file lacks timestamps, currency and provider metadata. Verify time zone and currency before substituting or comparing prices. |
| cost_final24.csv | Active technology assumptions. The notebook overrides selected values by scenario. |
| cost_final24.xlsx | Editable source workbook. Exporting it is a separate manual step. |
| costs_2035.csv | Reference data with source and unit columns. Check the upstream [PyPSA technology data](https://github.com/PyPSA/technology-data) revision and currency years before reuse. |
| Gas_CHP.csv and SMR_CHP.csv | Historical LCOE outputs. The notebook now computes these in memory. |

The study draws on [NREL ATB 2024](https://atb.nrel.gov/electricity/2024/data) and [DOE manufacturing footprints](https://www.energy.gov/cmei/ito/manufacturing-energy-and-carbon-footprints-2018-mecs). See the notebook introduction for the PyPSA examples and prior work. The projected technology costs and the historical electricity series refer to different years.

## Interpretation and reuse

Before comparing against the thesis, check the basis of each cost per MW of input versus electrical output, the currency of hourly prices and the treatment of tax. The LCOE calculation includes the tax column. The dispatch cost expressions for SMR links use fuel and variable O&M.

The repository includes a thesis PDF and third-party material. Check the applicable permissions for each source before redistributing code, data or figures. No project-wide licence is declared here.
