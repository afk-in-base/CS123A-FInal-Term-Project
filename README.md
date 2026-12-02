# CS123A-FInal-Term-Project
Using DT/RF to determine pathogenicity of Neurodegenerative genes

## Requirements
Libraries:
 - pandas --> analysis and filtering
 - matplotlib --> visualization
 - scikitlearn --> machine learning tools
  
## Data
2 datasets
 - ClinVar: human genomic variants --> https://ftp.ncbi.nlm.nih.gov/pub/clinvar/tab_delimited/
    Download the following labeled files and do not unzip: variant_summary.txt.gz
 - Amino Acid Properties: different properties that characterize amino acids
    Included here --> [AA_Prop.csv](https://github.com/user-attachments/files/35740418/AA_Prop.csv)
 - When following code, change file path to folder in which datasets were downloaded

## Methods
1. Filter ClinVar by gene symbol, assembly and clinical significance (pathogenic or benign)
2. Label reference, position, and alternate in dataframe
3. Add genes as seen fit to increase counts for benign or pathogenic
4. Extract necessary features from amino acid table, remove missing data and stop codons in 'alt'
5. Create labels for pathogenic (1) and benign (0)
6. Merge amino acid properties with filtered ClinVar dataset and create features
7. Show statistical summary to verify each gene contains the correct count
8. Train and evaluate a DT and RF

## Results
<img width="1220" height="551" alt="Decision_Tree_Updated" src="https://github.com/user-attachments/assets/18c2efae-19b2-4cc8-8580-07222beda10e" />
<img width="1530" height="324" alt="RF_Metrics" src="https://github.com/user-attachments/assets/cb826c21-8479-4ef4-9c4b-238e389ebc06" />
<img width="930" height="810" alt="Confusion_Matrix" src="https://github.com/user-attachments/assets/8895b5d2-5fab-47ef-853c-b92660226347" />

## How to run
Install all necessary libraries
Open notebook in Jupyter or VSCode and run all cells 
  Be sure to change file path to correct folder 
  
## Limitations
1. Contains fairly small dataset
2. Skewed ratio of pathogenic to benign variants
3. Only contains missense mutations (removed nonsense that introduced premature STOP codons)
