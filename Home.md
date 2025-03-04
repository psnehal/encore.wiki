# Jump to:
[Preparing Your Phenotype File](#preparing-your-phenotype-file)

[Running Your GWAS](#running-your-gwas)

# Getting Started

To get access to Encore, please send an email to [AIDHI-Support@umich.edu](mailto:AIDHI-Support@umich.edu) and we will walk you through the process. Keep in mind that to access Encore you will need to log into the U-M VPN (“UMVPN - All Traffic” or “UMHS SSL”). Encore is available at https://mgi-encore.arc-ts.umich.edu/.

## What is Encore?

Encore is a self-serve, web-based analysis tool for running genome-wide association studies (GWAS). Investigators are able to run GWAS in a point-and-click interface without needing to directly manipulate or "touch" the genetic data. Currently, Encore is in its beta testing stage so please contact us with questions, bug reports, or suggestions for improvement. Here's how Encore works:

1. Upload a phenotype file
2. Create/build your GWAS model (currently use either saige-bin or saige-qt; do not use Linear Wald)
3. Wait for your job to finish running on the computing cluster
4. Download summary statistics, view interactive plots, or share the output with other Encore users.

Please note that the Linear Wald test and Locuszoom feature are currently unavailable.

Encore works best when combined with some familiarity with model building, association analysis, and statistical genetics. Please contact us for any assistance! Encore also requires that you have defined and coded your phenotype to be analysis-ready.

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

`Pop adjust`: Select genetic principal components to adjust for population stratification in your model. We recommend using at least 5, but modern GWAS analyses typically use 10 PCs or more. These PCs are calculated in relation to the entire cohort. If you wish to use a different set of PCs (e.g. computed only in Europeans or only in your analysis sample), you will need to upload them as part of your phenotype file and select them under the `Covariates` input field.

`Model`: Encore currently supports a simple Linear Wald test for quantitative traits (EPACTS) and mixed model analyses for both quantitative and binary traits (SAIGE). We recommend SAIGE as it adjusts for relatedness among samples as well as case-control imbalance for binary traits. If you have not removed related individuals from your dataset, please do not use the EPACTS implementation. Currently these are the only types of models available in Encore, but we will make more available in the future. If you are interested in running a test that is currently not supported, please contact us.

![](https://github.com/psnehal/encore/blob/master/images/encore-select-options.png)

Finally, you can select additional options for your analysis, such as which variants to analyze and what name you would like to give your job. We recommend including the model in the name.