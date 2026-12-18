# Breast Cancer Coimbra — Text Version

A natural-language text version of the [Breast Cancer Coimbra dataset](https://archive.ics.uci.edu/dataset/451/breast+cancer+coimbra) (UCI Machine Learning Repository), created for use in NLP / text-classification experiments (e.g., fine-tuning or prompting LLMs on tabular-to-text clinical data).

## About

The original dataset contains 116 records (64 patients with breast cancer, 52 healthy controls) with 9 quantitative predictors — anthropometric measurements and routine blood-panel values — collected at the Gynaecology Department of the University Hospital Centre of Coimbra between 2009 and 2013.

Each record in this version was converted from its tabular row into a short clinical-style sentence using a fixed template, with continuous values rounded to an appropriate number of decimal places for readability. The template was:

> "The patient is {Age} years old with BMI {BMI}. Glucose level is {Glucose}, insulin is {Insulin}, and HOMA is {HOMA}. Leptin level is {Leptin}, adiponectin is {Adiponectin}, resistin is {Resistin}, and MCP-1 is {MCP-1}."

Text generation was assisted by ChatGPT, populating the template above from the original tabular values. The original class label (1 = healthy control, 2 = patient) is preserved unchanged.

## Files

- `Breast_Cancer_text.csv` — the text dataset. Two columns:
  - `text`: the natural-language clinical description
  - `label`: original class label (`1` = healthy control, `2` = patient with breast cancer)

## Example

| text | label |
|---|---|
| The patient is 48 years old with BMI 23.50. Glucose level is 70.0, insulin is 2.707, and HOMA is 0.467. Leptin level is 8.81, adiponectin is 9.70, resistin is 8.00, and MCP-1 is 417.11. | 1 |

## Source & Citation

This dataset is derived from the Breast Cancer Coimbra dataset, donated to the UCI Machine Learning Repository. If you use this dataset, please cite the original source:

> Patrício, M., Pereira, J., Crisóstomo, J., Matafome, P., Gomes, M., Seiça, R., & Caramelo, F. (2018). Breast Cancer Coimbra [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C52P59

Original paper:

> Patrício, M., Pereira, J., Crisóstomo, J., Matafome, P., Gomes, M., Seiça, R., & Caramelo, F. (2018). Using Resistin, glucose, age and BMI to predict the presence of breast cancer. BMC Cancer, 18, 29.

## License

The original dataset is released under a [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) license, which permits sharing and adaptation for any purpose with appropriate credit. This derivative text dataset is released under the same license — see LICENSE.

## Disclaimer

This dataset is intended for research and educational purposes only and is not validated for clinical or diagnostic use. Values were reformatted for readability and text generation was LLM-assisted, so users should verify against the original tabular dataset for any use requiring exact figures.
