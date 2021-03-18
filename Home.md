# Jump to:
[Preparing Your Phenotype File](#preparing-your-phenotype-file)

[Running Your GWAS](#running-your-gwas)

# Getting Started

To get access to Encore, please contact Snehal Patil at encore-mgi@umich.edu to be added to the whitelist. You will also need to log into the UM VPN while using Encore. 

## Preparing Your Phenotype File

Encore already contains the genotypes on the backend, so you do not need to upload or directly work with any genetic data files. However, you will need to upload a file containing the phenotypes you wish to analyze. This file should also contain any covariates that you wish to adjust for in your model.

Click "Upload Phenotype File" to upload a file for analysis.

![](https://github.com/psnehal/encore/blob/master/images/encore-upload-file.png)

Please ensure your phenotype file meets the following specifications:
* CSV or tab-delimited plain text
* Each row contains same number of fields
* Column headers included as first row
* Contains at least two columns: sample ID and phenotype values

Example Phenotype File:
```
ID                       PHENOTYPE      AGE       CHIP
XXXX-XXXX-XXXX-0001           0         45        1
XXXX-XXXX-XXXX-0002           1         32        1
XXXX-XXXX-XXXX-0003           0         76        0
XXXX-XXXX-XXXX-0004           0         55        1
```

IMPORTANT: Sample ID MUST be `DeID ID` from DataDirect. MRNs or biobank IDs will not work with Encore.

## Running Your GWAS

Once your phenotype file has been successfully uploaded, you can start submitting GWAS analysis jobs. Once submitted, jobs will be scheduled on the Great Lakes computing cluster and run in the order they were received as compute resources become available. You can check the status of your job at any time under the "Jobs" tab in the "Status" column.

To prepare and submit a GWAS job, click on "Build Model" on the pop-up that appears directly after uploading your phenotype file. Or, you can click on "Create a New Job from Existing Phenotypes" on the main page.

![](https://github.com/psnehal/encore/blob/master/images/encore-build-model.png)

`Genotypes`: By default, "MGI_Freeze3" is selected. This dataset is TOPMed-imputed and on build 38. Currently this is the only set of genotype data available for analysis. As we continue to add new freezes, you will find more options here.

`Phenotypes`: Select a phenotype file that you have uploaded.

`Response`: Select the column name for your main response variable/outcome.

`Covariates`: Select any covariates that you wish to adjust for in your model, such as age, sex, etc.

`Pop adjust`: Select genetic principal components to adjust for population stratification in your model. We recommend using at least 5, but modern GWAS analyses typically use up to 10 PCs. These PCs are calculated in relation to the entire cohort. If you wish to use a different set of PCs (e.g. computed only in Europeans or only in your analysis sample), you will need to upload them as part of your phenotype file and select them under the `Covariates` input field.

`Model`: Encore currently supports a simple Linear Wald test for quantitative traits (EPACTS) and mixed model analyses for both quantitative and binary traits (SAIGE). We recommend SAIGE as it adjusts for relatedness among samples as well as case-control imbalance for binary traits. If you have not removed related individuals from your dataset, please do not use the EPACTS implementation. Currently these are the only types of models available in Encore, but we will make more available in the future. If you are interested in running a test that is currently not supported, please contact us.

![](https://github.com/psnehal/encore/blob/master/images/encore-select-options.png)

Finally, you can select additional options for your analysis, such as which variants to analyze and what name you would like to give your job. We recommend including the model in the name.