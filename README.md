# TOP2A Drug Discovery Pipeline – QSAR-Based Bioactivity Prediction

This repository presents an end-to-end computational drug discovery pipeline focused on identifying and prioritizing potential inhibitors of DNA Topoisomerase II Alpha (TOP2A).

The project integrates bioactivity data curation, molecular descriptor-based QSAR modeling, machine learning regression, and a final prediction and prioritization workflow.

## Project Structure

- Part 1: Bioactivity data collection and curation from ChEMBL  
- Part 2: Exploratory data analysis  
- Part 3: Molecular descriptor generation and preprocessing  
- Part 4: Random Forest regression model development and validation  
- Part 5: Model benchmarking and selection  
- Part 6: Bioactivity prediction and prioritization of novel TOP2A inhibitors  

## Methodological Note

The initial QSAR workflow structure was inspired by publicly available educational resources (e.g., DataProfessor tutorials).  
The pipeline was subsequently extended, restructured, and adapted into a disease-specific TOP2A drug discovery framework.

## Output

The final ranked candidate molecules are exported as:

data/TOP2A_Part6_Final_Ranked_Candidates.csv

## Tools Used

- Python  
- RDKit  
- scikit-learn  
- pandas, numpy  

## Disclaimer

This project is intended for academic and educational purposes only. All predictions are computational and require experimental validation.
