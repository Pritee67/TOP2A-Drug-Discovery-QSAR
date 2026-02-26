# TOP2A QSAR-Based Bioactivity Prediction Pipeline 

This repository presents a structured computational workflow for modeling and prioritizing bioactive compounds targeting DNA Topoisomerase II Alpha (TOP2A).

The project integrates bioactivity data curation, molecular descriptor-based QSAR modeling, machine learning regression, and a final prediction and prioritization workflow.

## Target Information

Protein: DNA Topoisomerase II Alpha (TOP2A)
ChEMBL Target ID: CHEMBL1806
Organism: Homo sapiens

## Project Structure

- Part 1: Bioactivity data collection and curation from ChEMBL  
- Part 2: Exploratory data analysis  
- Part 3: Molecular descriptor generation and preprocessing  
- Part 4: Random Forest regression model development and validation  
- Part 5: Model benchmarking and selection  
- Part 6: Bioactivity prediction and prioritization of novel TOP2A inhibitors  


## Output

The final ranked candidate molecules are exported as:

data/TOP2A_Part6_Final_Ranked_Candidates.csv

## Tools Used

-Python ≥ 3.9
-RDKit
-scikit-learn
-pandas
-numpy
-matplotlib / seaborn
-LazyPredict (for model benchmarking)

## Usage

-Clone or download this repository
-Install required dependencies
-Run notebooks sequentially (Part 1 → Part 6)
-Output files are generated automatically within the project directory

## Disclaimer

This project is intended for academic purposes only. All predictions are computational and require experimental validation.

