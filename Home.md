# OOTO PROGRAM INSTRUCTIONS

## Descriptor Tab:
### Input: 
Variable File (.txt file): this should contain the description of each variable of the dataset. An example variable file would be the “Variable_Label.txt” provided. 

Format:
The .txt file can have comments. The .txt file should only have one variable per line and should follow the format: 

`/* comment */`

`<variable1> = “<variable1 description>”`

  `.`

  `.`

  `.`

`<variablen> = “<variablen description>”`
    
Values File (.txt file): this should contain the description of each value for every variable in the dataset. An example variable file would be the “Values_Label.txt” provided.

Format:
The .txt file can also contain comments. For every variable having k values, the .txt file should follow the format (should only have one entry per line):

`value <variable code>`

`<key1> = “<key1 description>"`

  `.`

  `.`

  `.`

`<keyk> = “<keyk description>";`

`/* comment */`
    
        
### Output: 
“InitialVarDesc.csv”: Contains the descriptions of the variables merged with the descriptions of the values of the dataset to be processed. This will be used as an input for the Preprocessor Tab.
Rows having the character ‘V’ on the first column represents an instance of a variable. The second column contains the variable code, while the third column contains the description of the variable. This will be followed by the unique values under the variable. The first column contains the key of the value while the second column contains the description of the value.

## Preprocessor Tab:
### Input: 
Variable Description (.csv file): This should be set to the CSV file that produced by the Descriptor Tab.
Raw Dataset (.csv file): CSV file containing the instances to be preprocessed (grouping of values in the case of the UNICEF dataset). The first column should contain the label. The succeeding columns should contain values for the features.
### Output: 
“Preprocessed Dataset.csv”: Contains the updated dataset to be used for the proceeding tabs.
“Updated-Variables.csv”: Contains the updated variables description which will be used as an for the Chi Test Tab.
Rows having the character ‘V’ on the first column represents an instance of a variable. The second column contains the variable code, while the third column contains the description of the variable. This will be followed by the unique values under the variable. The first column contains the key of the value while the second column contains the description of the value.

## SOM Tab:
### Input:
CSV file containing the instances to be clustered using the Self-Organizing Maps (SOM) algorithm. Each row contains details about an instance. The first column should contain the label. The succeeding columns should contain values for the features. The CSV file may or may not contain a header file.
### Output:
A CSV file containing the weights of each node in the SOM. Each row represents details about a node in the SOM. The first column contains the row and the column of the node respectively, separated by a semicolon (;). The succeeding columns represent the weights of the node for each feature, arranged according to the order of features of the instances.

## K-Means Tab:
### Input:
CSV file containing the instances to be clustered using the k-Means algorithm. Each row contains details about an instance. The first column should contain the label. The succeeding columns should contain values for the features. The CSV file may or may not contain a header file.
### Output:
K number of CSV files which each contains the instances grouped together in a cluster. The filename of the output files contains the cluster number. Each row contains details about an instance. The first column contains the label of the instances. The succeeding columns contain values for the features. 

## SOM Uploader:
### Input:
Cluster Files (.csv file): K number of CSV files  which each contains the instances grouped together in a cluster. The filename of the input files should contain the cluster number. The files is the clustered trained weights of the SOM produced from the instances file.
Instances File (.csv file): CSV file containing the instances clustered using the Self-Organizing Maps (SOM) algorithm. Each row contains details about an instance. The first column should contain the label. The succeeding columns should contain values for the features. 
Save Path: Directory to save file 
### Output:
A CSV file containing the upload SOM map.

## Chi Test Tab:
### Input:
CSV Files containing entries to be Chi tested. It must be formatted so that the first column contains the labels and each file must contain a header with equal equal number of rows.   
### Output:
Contains the questions, question codes, Chi Stats, Higher or Lower and Degree of freedom. The higher or lower flag signifies if the expected “1’s” or yeses are higher than its expected value.  
    
