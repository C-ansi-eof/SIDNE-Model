# SIDNE — Spain Industry Decarbonisation with Nuclear Energy

SIDNE is a techno-economic optimisation model built with [PyPSA](https://pypsa.org). It compares small modular reactor (SMR) and natural gas cogeneration (CHP) for a representative Spanish chemical cluster that needs 135 MW of electricity and 294 MW of process heat. The model finds the carbon price at which nuclear cogeneration becomes competitive, and how that threshold moves with investment cost, gas price and heat efficiency.

This repository holds the model and data of the bachelor's thesis *Potencial económico de los reactores modulares pequeños para descarbonizar la industria química en España* (Carlos Olmos Alonso, ETSII, Universidad Politécnica de Madrid, June 2025). The full report (in Spanish) is [in this repository](Informe_Completo_Potencial_econ%C3%B3mico_de_los_SMRs_para_descarbonizar_la_Industria_qu%C3%ADmica_Espa%C3%B1ola_Carlos_Olmos_Alonso.pdf).

## Main result

With a 27 % thermal efficiency SMR, cost parity with gas CHP is reached at a carbon price of about 170 USD/tCO₂, when SMR CAPEX is below about 5,500 USD/kWe and gas costs more than about 23 USD/MWh. Each cell of the heat map is the carbon price threshold for one pair of SMR CAPEX and gas price.

![Carbon price threshold by SMR CAPEX and natural gas cost](figures/heatmap_co2_threshold.png)

## Model outline

![SIDNE model scheme](SIDNE_model_scheme.png)

The notebook introduction explains each component, the hypotheses and the data sources.

## Run the study

From the repository root in an Anaconda prompt on Windows:

```sh
conda env create -f PYsimul2env.yml
conda activate PYsimul
jupyter lab SMR_multilink.ipynb
```

Select the PYsimul interpreter. The environment export pins Windows builds, Python 3.11 and PyPSA 0.33.2. HiGHS is included. Start with a fresh kernel and run the imports and section 1.1 for a single annual optimisation. Run the sections in order for the full study. Repeated annual solves can take considerable time.

The notebook keeps its saved outputs so that results and figures can be read on GitHub without running it. Sections 1 to 5 show the outputs of the thesis run (July 2025). Section 6 (appendix) was re-run in December 2026 after fixing how it loads its cost data, so its values differ from earlier versions.

## Reading the results

- Section 1.2 estimates a carbon shadow price from the emissions constraint. Section 2 records the first tested carbon price with installed SMR capacity above numerical tolerance. Its grid runs from 10 to 320 USD/tCO₂ in steps of 10. A missing threshold can mean the grid was exhausted.
- Sections 3 and 4 vary investment and fuel costs. Section 5 computes the two-dimensional heat map at 27 % thermal efficiency. Its plotting cells require the preceding results matrix.
- Section 6 includes an additional constrained solve and a separate electricity LCOE calculation. The last sweep interpolates a crossing inside the tested range. This metric uses annual generation and discounted cash flows and is distinct from the CHP shadow price.

## Repository contents

| File | Role |
| --- | --- |
| `SMR_multilink.ipynb` | The SIDNE model: optimisation, sensitivity analyses and figures. |
| `packages.py` | Helper functions: annualisation, checked optimisation and LCOE. |
| `PYsimul2env.yml` | Conda environment (Windows). |
| `ES_Price.csv` | 8,760 hourly electricity prices assigned in row order to 2023. The file lacks timestamps, currency and provider metadata. Verify time zone and currency before substituting or comparing prices. |
| `cost_final24.csv` | Active technology assumptions. The notebook overrides selected values by scenario. |
| `cost_final24.xlsx` | Editable source workbook. Exporting it to CSV is a separate manual step (see the commented cell in the notebook). |
| `costs_2035.csv` | Reference data with source and unit columns, from [PyPSA technology-data](https://github.com/PyPSA/technology-data). Check the upstream revision and currency years before reuse. |
| `Gas_CHP.csv`, `SMR_CHP.csv` | Historical LCOE outputs. The notebook now computes these in memory. |
| `figures/`, `*.png` | Model scheme, electricity price plot and heat map. |
| `Informe_Completo_….pdf` | Full thesis report (Spanish). |

The study draws on [NREL ATB 2024](https://atb.nrel.gov/electricity/2024/data), [IEA World Energy Outlook 2024](https://www.iea.org/reports/world-energy-outlook-2024), [DOE manufacturing footprints](https://www.energy.gov/cmei/ito/manufacturing-energy-and-carbon-footprints-2018-mecs) and [PyPSA technology-data](https://github.com/PyPSA/technology-data). The projected technology costs and the historical electricity series refer to different years.

## Building on this work

SIDNE is meant to be extended. Open points and ideas:

- Review the cost basis of the SMR link (CAPEX per MW of electrical output versus link input power), the nuclear tax value of 16.31, the 0.33 divisor of `NGas_max` and the currency year of each input.
- Update input data (technology costs, gas and carbon price scenarios, hourly electricity prices) to newer releases.
- Add other technologies (heat pumps, electric boilers, hydrogen, storage) or several industrial sites.
- Make the environment cross-platform and move inputs into a `data/` folder with their metadata.

Before comparing against the thesis, check the basis of each cost per MW of input versus electrical output, the currency of hourly prices and the treatment of tax. The LCOE calculation includes the tax column. The dispatch cost expressions for SMR links use fuel and variable O&M.

To contribute, fork the repository, work on a branch and open a pull request.

## Licence

The code (`SMR_multilink.ipynb`, `packages.py`) is released under the [MIT Licence](LICENSE). The thesis report and original figures are © Carlos Olmos Alonso; contact the author before reusing them. Input data from third parties (IEA, NREL, PyPSA technology-data, electricity prices) keep the licences and terms of use of their original sources, which the MIT Licence does not change.

## How to cite

Use the *Cite this repository* button on GitHub, or:

> Olmos Alonso, C. (2025). *SIDNE: Spain Industry Decarbonisation with Nuclear Energy* [Computer software]. Bachelor's thesis, ETSII, Universidad Politécnica de Madrid. https://github.com/carlos-olmos/SIDNE-Model

## Acknowledgements

Supervised by Óscar Luis Cabellos de Francisco, with Antonio Vayá Soler as co-supervisor. The model builds on the PyPSA examples linked in the notebook and on previous work by Antonio Vayá and Daniel Juiz.
