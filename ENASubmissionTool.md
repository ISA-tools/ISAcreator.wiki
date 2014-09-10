# Submission of nucleotide sequencing and metagenomics metadata: Integration with ENA web services API

## ENA Submission Tool

Since version 1.7.8, ISAcreator supports submission of metadata to the [European Bioinformatics Institute](http://www.ebi.ac.uk/) (EBI) [European Nucleotide Archive](http://www.ebi.ac.uk/ena/) (ENA) and [Metagenomics portal](https://www.ebi.ac.uk/metagenomics/) (EMG). This functionality relies on [ENA REST services](https://www.ebi.ac.uk/ena/about/training/sra_rest_tutorial) and requires the user to register an account (either through [ENA](https://www.ebi.ac.uk/ena/submit/sra/#registration) or [EMG](https://www.ebi.ac.uk/metagenomics/register)) and [upload the data files](http://www.ebi.ac.uk/ena/about/sra_data_upload) before the submission of the metadata.

### Submit to ENA Menu
 
The ISAcreator File menu now contains an option to Submit to ENA. Once you opened the ISA-Tab files of your sequencing experiment, you can use this option to validate, convert to SRA-xml and submit to the ENA repository.
![ISAcreator File Menu](https://isatools.files.wordpress.com/2014/09/isacreator-filemenu-submittoena.png)


### Menu screen

From the initial ENA submission screen you can choose to create a new submission or update an existing one.
![Initial Menu Screen](https://isatools.files.wordpress.com/2014/09/screen-shot-2014-09-03-at-18-32-52.png)

### Choose Server

Then, you can choose from the test, development or production servers from ENA to give the freedom to test your upload before doing it for real. 
![Select server](https://isatools.files.wordpress.com/2014/09/screen-shot-2014-09-03-at-18-33-13.png)

### Enter login details and metadata

Next you need to enter your login details for the ENA Dropbox. Instructions on how to create an account for ENA are available [here](https://www.ebi.ac.uk/ena/submit/sra/#registration) and for EBI Metagenomics are available [here](https://www.ebi.ac.uk/metagenomics/register).

Finally, you can enter the SRA Centre Name, Broker Name and Lab Name (if different from the ones declared in the ISA-Tab files). You need to contact ENA to get these details. 
![Enter details](https://isatools.files.wordpress.com/2014/09/screen-shot-2014-09-03-at-18-33-27.png)

When you press the Next button, the ISA-Tab files will be validated, converted to SRA-xml and submitted to ENA with the credentials provided. As stated above, the data files have to be previously uploaded to the ENA Dropbox using one of the [data upload methods provided by ENA](http://www.ebi.ac.uk/ena/about/sra_data_upload).

If validation, conversion or submission fail, you will be notified with an error screen detailing the problem. For example, this screen shows a submission failure as the data files were not previously uploaded:

![Submission Failure](https://isatools.files.wordpress.com/2014/09/ena-submission-error-data-files.png)

If validation, conversion and submission are successful, you will see a screen with the accession numbers assigned at ENA for studies, experiments, runs and samples. See the example below.

![Submission Success](https://isatools.files.wordpress.com/2014/09/ena-submission-success.png)

## Video Tutorial

[Here](https://www.dropbox.com/s/d1ebq0v80ylka5x/2014-09-08_10-09-01.mp4?dl=0) you can see a video tutorial about the ENA submission.