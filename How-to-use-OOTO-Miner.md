
***

1) Feed your Variables.txt and Values.txt files into the Variable Descriptor tab. Output: Initial Variable Descriptor.csv (used for Step 2)
- **Variables.txt** contains the question code and its corresponding question.
- **Values.txt** contains the permissible answers for each question
- **Initial Variable Descriptor.csv or InitialVarDesc.csv (IVD)** is a sheet containing all of the questions, their corresponding codes and answer choices.

***

2) Feed the Initial Variable Descriptor into the Pre-Processor tab. Manually filter your raw data by your desired criteria (by prov, by brgy. etc.) using any Spreadsheet application (e.g. Microsoft Excel). Then, remove the unnecessary columns in your Raw Data set ( and then feed into the Pre-Processor tab. Output: Pre-Processed Dataset.csv and Updated-Variables.csv
- **Preprocessed Dataset.csv** is the dataset that was modified such that it can be used for the Chi Test. 
Repeat this step as many times until you get the datasets that you need.
- **Updated-Variables.csv** is the IVD that was modified to be fit for the Chi Test

***

3) Feed the 2-3 desired (the ones you wanna compare) pre-processed datasets into the Chi Test Tab. This will output the chi-square results where you can check the questions answered that seem to be OTTO. Output: Chi-square, degree of freedom of each question inside save.csv
- **save.csv** is the result set containing the chi-square values of each question in the Updated-Variables.csv