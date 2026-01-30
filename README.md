# NHS Antipsychotic Medications Analysis

Analysis of NHS prescription data for antipsychotic medications in England from 2016-2024.


### Key Findings:

1. **Overall Growth:** Antipsychotic prescribing increased by 19.3% from 2016 to 2024.

2. **Age Patterns:** Peak prescribing occurs in ages 50-59, shifting from 50-54 in 2016 to 55-59 in 2024. Prescribing increased particularly in older age groups (55+), suggesting an aging patient population.

3. **Gender Disparity:** Women received 11.1% more prescriptions than men in 2016, widening to 17.2% more by 2024. Female prescribing is growing faster than male prescribing.

### Data Source:
NHS Business Services Authority - Medicines Used in Mental Health (BNF 0402)

## Data

Download the data file from [NHS BSA - Medicines Used in Mental Health](https://www.nhsbsa.nhs.uk/statistical-collections/medicines-used-mental-health-england)

Place the file `mumh_bnf0402_2024.xlsx` in the project directory before running the notebook.


## Technologies Used

- Python 3.x
- pandas - Data manipulation and analysis
- matplotlib - Data visualization
- Jupyter Notebook - Interactive analysis environment

## Installation
```bash
# Install required packages
pip install -r requirements.txt
```

## Usage

1. Download the data file from NHS BSA website
2. Place `mumh_bnf0402_2024.xlsx` in the project directory
3. Open the Jupyter notebook:
```bash
jupyter notebook antipsychotic_analysis.ipynb
```
4. Run cells sequentially

## Project Structure
```
antipsychotic-analysis/
│
├── README.md
├── antipsychotic_analysis.ipynb
├── requirements.txt
└── mumh_bnf0402_2024.xlsx
```

## Author

LAURA JANE

## License

MIT License

## Acknowledgments

NHS Business Services Authority for providing public access to prescription data.