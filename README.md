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
    Included here -->
0AA, 1 letter,3 letter,MW, CpKa, NpKa,Isoelectric,Hydrophobicity,Group
1Alanine, A, Ala,89.09,2.34,9.69,6,1.8, NP
2Arginine, R, Arg,174.2,2.17,9.04,10.76,-4.5, C
3Asparagine, N, Asn,132.12,2.02,8.8,5.41,-3.5, P
4Aspartate, D, Asp,133.1,1.88,9.6,2.77,-3.5, C
5Cysteine, C, Cys,121.16,1.96,10.28,5.07,2.5, S
6,Glutamate, E, Glu,147.13,2.19,9.67,3.22,-3.5, C
7,Glutamine, Q, Gln,146.15,2.17,9.13,5.65,-3.5, P
8,Glycine, G, Gly,75.07,2.34,9.6,5.97,-0.4, S
9,Histidine, H, His,155.16,1.82,9.17,7.59,-3.2, C
10,Isoleucine, I, Ile,131.17,2.36,9.6,6.02,4.5, NP
11,Leucine, L, Leu,131.17,2.36,9.6,5.98,3.8, NP
12,Lysine, K, Lys,146.19,2.18,8.95,9.74,-3.9, C
13,Methionine, M, Met,149.21,2.28,9.21,5.74,1.9, NP
14,Phenylalanine, F, Phe,165.19,1.83,9.13,5.48,2.8, A
15,Proline, P, Pro,115.13,1.99,10.6,6.3,-1.6, S
16,Serine, S, Ser,105.09,2.21,9.15,5.68,-0.8, P
17,Threonine, T, Thr,119.12,2.09,9.1,5.6,-0.7, P
18,Tryptophan, W, Trp,204.23,2.83,9.39,5.89,-0.9, A
19,Tyrosine, Y, Tyr,181.19,2.2,9.11,5.66,-1.3, A
20,Valine, V, Val,117.15,2.32,9.62,5.96,4.2, NP
[AA_Prop.csv](https://github.com/user-attachments/files/35740418/AA_Prop.csv)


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
