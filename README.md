# High blood pressure and unawareness among adults aged 45+ in Kutaisi, Georgia

Analysis code for a cross-sectional study of a free blood pressure screening held in Kutaisi, Georgia, from 1 to 25 August 2023. Of the 412 adults aged 45 or older who were screened, the study estimates:

1. **Prevalence:** the proportion with high blood pressure.
2. **Awareness:** among those with high blood pressure, the proportion never previously diagnosed.
3. **Associated factors:** associations with age, sex, BMI and smoking (multivariable logistic regression).

**High blood pressure** means SBP ≥140 mmHg or DBP ≥90 mmHg at screening, or current use of blood pressure medication (ESH 2023). A sensitivity analysis uses the ≥130/80 mmHg threshold from the 2017 ACC/AHA guideline.

## Main results (real data)

| | Estimate (95% CI) |
|---|---|
| Prevalence of high BP | 55.1% (50.3–59.8), 227/412 |
| Unaware, among those with high BP | 48.9% (42.5–55.4), 111/227 |
| Prevalence at ≥130/80 mmHg | 76.5% (72.1–80.3), 315/412 |
| OR per year of age | 1.05 (1.03–1.08) |
| OR per kg/m² of BMI | 1.06 (1.02–1.11) |




## Repository structure

```
├── notebooks/
│   ├── 00_data_inventory.ipynb   
│   ├── 01_cleaning.ipynb         
│   ├── 02_analysis.ipynb        
│   └── 03_figures.ipynb          
├── figures/
├── Paper/                     
├── requirements.txt
└── README.md
```
## Data availability

The data come from a community blood pressure screening in Kutaisi, Georgia (August 2023). Participants gave verbal consent only, and they did not agree to their data being shared publicly. For that reason the data are not included in this repository, and the notebooks cannot be run without them. The code is shared so the analysis steps can be read and checked.

## How to run

python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

The screening data are not included in this repository. They come from a community screening without formal ethics approval and cannot be shared publicly. To run the analysis, place the de-identified file `bp_deidentified_working.csv` in the project root (available from the author on request).

Then run the notebooks in order, `00` → `03`.

Notes:
- `01_cleaning.ipynb` sets one implausible weight (study ID `S163`) to missing.
- The notebooks write their outputs to `figures/` and `or_table.csv`.

## Limitations

Blood pressure was measured at a single visit with one recorded reading. Devices and arm were not standardised, and height and weight were self-reported. Participants were a convenience sample attending a hospital screening. See the manuscript for full details.
