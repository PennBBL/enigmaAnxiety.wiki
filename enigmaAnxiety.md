Authors:  
Antonia Kaczkurkin    |    Date: 04/7/2019      |     Subcortical instructions   
  
Bart Larsen           |    Date: 01/13/2020     |     Cortical instructions  

# Table of Contents  
[Current ENIGMA Anxiety projects ](#current)  
[New project inquiries  ](#new)  
[Creating covariates  ](#covariates)  
[Zip subcortex files for transfer ](#zip)  
[Subcortical extraction and QA](#subcortex)  
[Cortical extraction and QA](#cortex)  

# Current ENIGMA Anxiety projects  <a name="current"></a>

1. Generalized Anxiety Disorder (GAD; n=27) vs. TD (n=428)  
   1. Project focusing on cortical and subcortical volumes led by Danny Pine's group at NIH.  
      1. Main contact: Hannah Zwiebel (hannah.zwiebel@nih.gov)  
      2. Files we have sent:  
         1. Raw T1 images for n=428 typically developing youth:  
            `/data/jux/BBL/projects/enigmaAnxiety/raw/PNC_TD.tar.gz`  
         2. Raw T1 images for n=27 youth meeting screening criteria for GAD:  
            `/data/jux/BBL/projects/enigmaAnxiety/raw/PNC_GAD.tar.gz`  
         3. Covariates file (demographics, etc) for GAD and TD:  
            `/data/jux/BBL/projects/enigmaAnxiety/covariates/PNC_n455_TD_GAD_covariates.csv`
         4. Subcortical data:
         5. Cortical data:


2. Social Anxiety Disorder (SAD; n=328) vs. TD (n=428)  
   1. Project focusing on subcortical volumes.  
      1. Main contacts: Nynke Groenewold at University of Cape Town (nynke.groenewold@uct.ac.za) and Janna Marie Bas-Hoogendam at Leiden University (j.m.hoogendam@fsw.leidenuniv.nl)  
      2. Files we have sent:  
         1. LandRvolumes.csv, histograms, and SummaryStats.txt for n=428 typically developing youth:  
            `/data/jux/BBL/projects/enigmaAnxiety/figures/Td_QA/PNC_TD_LandRvolumes.tar.gz`  
         2. LandRvolumes.csv, histograms, and SummaryStats.txt for n=328 youth meeting screening criteria for SAD:  
            `/data/jux/BBL/projects/enigmaAnxiety/figures/Soc_QA/PNC_SAD_LandRvolumes.tar.gz`  
         3. Covariates file (demographics, etc) for SAD and TD:  
            `/data/jux/BBL/projects/enigmaAnxiety/covariates/PNC_n756_TD_SAD_covariates.csv`  
   2. Project focusing on cortical volumes
         1. We are not doing region-based QC. We will send our data and the QC outputs from their scripts.

4. Panic disorder (PD; n=14) vs. TD (n=428)  
   1. Project focusing on subcortical volumes.  
      1. Main contacts: Moji Aghajani (m.aghajani@vumc.nl) and Dick Veltman at (d.veltman@ggzingeest.nl) at VU University Medical Center Amsterdam  
      2. Files we have sent:  
         1. LandRvolumes.csv, histograms, and SummaryStats.txt for n=428 typically developing youth:  
            `/data/jux/BBL/projects/enigmaAnxiety/figures/Td_QA/PNC_TD_LandRvolumes.tar.gz`  
         2. LandRvolumes.csv, histograms, and SummaryStats.txt for n=14 youth meeting screening criteria for SAD:  
            `/data/jux/BBL/projects/enigmaAnxiety/figures/Pan_QA/PNC_PD_LandRvolumes.tar.gz`  
         3. Covariates file (demographics, etc) for PD and TD:  
            `/data/jux/BBL/projects/enigmaAnxiety/covariates/PNC_n442_TD_PD_covariates.csv`  

4. Specific Phobia (n=426) vs. TD (n=428)  
   1. Project focusing on subcortical volumes.  
      1. Main contacts: Kevin Hilbert at Humboldt University of Berlin (kevin.hilbert@hu-berlin.de)  
      2. Files we have sent:  
         1. New project inquiry Excel (number of subjects per anxiety group, etc.)  
            [`ENIGMA_ANX_overviewsites_final.xlsx`] https://github.com/PennBBL/enigmaAnxiety/blob/master/ENIGMA_ANX_overviewsites_final.xlsx)
         2. LandRvolumes.csv, histograms, and SummaryStats.txt for n=428 typically developing youth:  
            `/data/jux/BBL/projects/enigmaAnxiety/figures/Td_QA/PNC_TD_LandRvolumes.tar.gz`  
         3. LandRvolumes.csv, histograms, and SummaryStats.txt for n=426 youth meeting screening criteria for SPh:  
            `/data/jux/BBL/projects/enigmaAnxiety/figures/Sph_QA/PNC_SPH_LandRvolumes.tar.gz`  
         4. Covariates file (demographics, etc) for SPh and TD:  
            `/data/jux/BBL/projects/enigmaAnxiety/covariates/PNC_n854_TD_SPH_covariates.csv`  


# New project inquiries <a name="new"></a> 

1. New project inquiries typically come to the PIs and are forwarded to us (the postdocs). If an inquiry comes directly to you, you will need to get PI approval of our involvement from Ted and Raquel before proceeding.  
   1. There are usually 3 options for project involvement:  
      1. We run the analyses ourselves and provide only summary statistics (no covariates files, LandRvolumes files, or raw data are given).  
      2. We run cortical and/or subcortical segmentation, QA the data, and provide this data in an LandRvolumes file along with a covariates file.  
         1. Projects that fall under this category:  
            1. subcortical Panic  
            2. subcortical Social Anxiety Disorder  
      3. We provide raw data files and a covariates file.  
         1. Projects that fall under this category:  
            1. subcortical/cortical GAD
2. New project collaborators typically ask for an excel with relevant info about our sample to plan their projects.  
   1. An example excel that has been filled out: [`ENIGMA_ANX_overviewsites_final.xlsx`](https://github.com/PennBBL/enigmaAnxiety/blob/master/ENIGMA_ANX_overviewsites_final.xlsx)  
   2. Use the script [`NewInquiry.R`](https://github.com/PennBBL/enigmaAnxiety/blob/master/NewInquiry.R) to gather the information needed to fill out this excel.  

# Creating covariates files  <a name="covariates"></a>

1. Use the script [`DataPrepWithCovariates.R`](https://github.com/PennBBL/enigmaAnxiety/blob/master/DataPrepWithCovariates.R) to prep the subject-level data for the ENIGMA Anxiety projects, including creating covariates files with the consortium requested variable names.  
   1. This has been done for GAD and SAD.  
   2. For new projects, copy the GAD or SAD section near the end of the script and replace GAD or SAD with the relevant anxiety disorder.  
2. The `DataPrepWithCovariates.R` script will:  
   1. Load the data files  
   2. Extract the relevant variables  
   3. Merge the files  
   4. Apply exclusions  
   5. Subset to only TD and those with the relevant anxiety diagnosis  
   6. Save a list of bblids and scanids for zipping files  
   7. Save the covariates file as a .csv file  
3. NOTE: Comorbidity is okay across anxiety diagnoses (subjects can be in more than one anxiety category).  

# Zip subcortex files for transfer  <a name="zip"></a>

1. The script [`DataPrepWithCovariates.R`](https://github.com/PennBBL/enigmaAnxiety/blob/master/DataPrepWithCovariates.R) will create lists of bblids for zipping nifti files for transferring.
   1. This has been done for GAD and TD.  
   2. NOTE: ENIGMA collaborators prefer the TD and anxiety patients to be compressed into separate files.
2. Use the scripts [`ZipFiles_GAD.sh`](https://github.com/PennBBL/enigmaAnxiety/blob/master/ZipFiles_GAD.sh) and [`ZipFiles_TD.sh`](https://github.com/PennBBL/enigmaAnxiety/blob/master/ZipFiles_TD.sh) to:  
   1. Create a list of paths to each subject's data  
   2. Zip the files into a .tar.gz file  

## Transfer subcortex files with Globus  

1. To transfer zipped raw data files, first be sure you have Ted and Raquel's approval.  
2. Download a Globus Personal account to your laptop  
   1. NOTE: You cannot upload data to Globus through the UPenn firewall, even with a Globus Personal account (UPenn IT couldn't figure out how to get around this).  
   2. Instead, you will need to use a fast, non-uphs internet connection, such as the UPenn guest wifi.  
3. Click on the Globus link provided from the site collaborator  
4. Click on the `Endpoints` tab on the left hand side menu  
5. Under the `Shared with you tab`, choose `ENIGMA Data transfer` (this name might differ by site - check with the site collaborator)  
6. If it doesn’t open automatically, choose `Open in File Manager`  
7. ENIGMA should be on the left side. On the right side, click on the empty `Collection` search bar.  
8. A new window will open. Go to the `Your Collections` tab and choose `BBL laptop` (or whatever name you created when you downloaded Globus Personal to your laptop).  
9. If nothing shows up, click on the `Path` empty search bar. It should then auto populate with `/~/` and show the contents of your home/ mac folder  
10. Click on the file to upload and choose `Start`  
11. You will see a green message that says `Transfer request submitted successfully. Task id:` CNTRL-click on the task id to open a window that shows the status of the transfer. `Bytes transferred` only updates every minute or so.  
12. When done uploading, go to `File Manager` and `ENIGMA Data transfer` to see the files uploaded.  
13. If needed, files can be deleted by clicking on the file name and choosing `Delete selected`  

# Subcortical extraction and QA  <a name="subcortex"></a>

This is a supplement to [`Instructions Freesurfer subcortical segmentation.doc`](https://github.com/PennBBL/enigmaAnxiety/blob/master/Instructions%20Freesurfer%20subcortical%20segmentation.doc) which has detailed steps.  

1. Run `recon-all` in freesurfer (steps 1-3 in [`Instructions Freesurfer subcortical segmentation`](https://github.com/PennBBL/enigmaAnxiety/blob/master/Instructions%20Freesurfer%20subcortical%20segmentation.doc)).  
   1. These steps can be skipped because all PNC data (n=1601) was run through the recon-all freesurfer pipeline by Megan Quarmely and reproduced by Lauren Beard.  
   2. The directory for the freesurfer results is here:  
`/data/joy/BBL/studies/pnc/processedData/structural/freesurfer53`  

2. Extract the subcortical and ICV volume values (step 4 in [`Instructions Freesurfer subcortical segmentation`](https://github.com/PennBBL/enigmaAnxiety/blob/master/Instructions%20Freesurfer%20subcortical%20segmentation.doc)).  
   1. The script [`DataPrepWithCovariates.R`](https://github.com/PennBBL/enigmaAnxiety/blob/master/DataPrepWithCovariates.R) will save a list of bblids and scanids for all anxiety patients and TD (n=1120).  
   2. Use this list of bblids in the script [`ExtractSubcortVol.sh`](https://github.com/PennBBL/enigmaAnxiety/blob/master/ExtractSubcortVol.sh) to extract the subcortical and ICV volumes for each subject and save in the file `LandRvolume.csv`  

3. Use the script [`SubsetByDiag_beforeQA.R`](https://github.com/PennBBL/enigmaAnxiety/blob/master/SubsetByDiag_beforeQA.R) to subset by each group (panic, social anxiety, GAD, specific phobia, and TD) and save each `LandRvolumes.csv` file in a separate folder.  
   1. This is done to create histograms for patients and controls separately in the next step.  

4. Generate histogram plots (for detecting outliers) and outlier log files (steps 5 and 6 in [`Instructions Freesurfer subcortical segmentation`](https://github.com/PennBBL/enigmaAnxiety/blob/master/Instructions%20Freesurfer%20subcortical%20segmentation.doc))  
   1. Use the script [`enigma_plots.R`](https://github.com/PennBBL/enigmaAnxiety/blob/master/enigma_plots.R) to generate the histograms  
      1. Copy `enigma_plots.R` into `/data/jux/BBL/projects/enigmaAnxiety/figures/AllAnxTd`  
      2. To run the script, cd to that folder and type:  
```
      R --no-save --slave < enigma_plots.R
```  

5. Generate histograms in the same way for Pan, Soc, Gad, Sph, and Td (ENIGMA collaborators want separate histograms for patients and controls)  

6. Use the script [`outlier_LandRvolumes.R`](https://github.com/PennBBL/enigmaAnxiety/blob/master/outlier_LandRvolumes.R) to generate a log file that will tell you which subjects are outliers.  
      1. Copy `outlier_LandRvolumes.R` into `/data/jux/BBL/projects/enigmaAnxiety/figures/AllAnxTd`  
      2. Cd to that folder and type:  
```
      R --no-save --slave < outlier_LandRvolumes.R > outliers.log  
```  
      
7. Generate the `outliers.log` in the same way for Pan, Soc, Gad, Sph, and Td  

8. Create pngs for quality checking (step 7 in [`Instructions Freesurfer subcortical segmentation`](https://github.com/PennBBL/enigmaAnxiety/blob/master/Instructions%20Freesurfer%20subcortical%20segmentation.doc))  
   1. Run the script [`MakePngs.m`](https://github.com/PennBBL/enigmaAnxiety/blob/master/MakePngs.m) using the following procedure (otherwise, you will get errors about "crash dumps" because of too little memory)  
```
      ssh -Y {USERNAME}  
```  
```
      ssh -Y compute-0-0  
```  
```
      screen -S enigmaAnxiety  
```  
```
      qlogin  
```  
```
      cd /data/jux/BBL/projects/enigmaAnxiety/scripts/enigmaAnxiety/  
```  
```
      matlab -nodisplay  
```  
```
      MakePngs  
```  
NOTE: `MakePngs.m` creates multiple .png images for each subject in separate folders the `QC/` directory. It takes over 24 hours to run 1120 subjects.  

Some helpful screen commands:  

Make a new screen window:  
   `screen -S NameOfScreen`  
Detach screen:  
   `CNTRL+A followed by D`  
To see your running screens:  
   `screen -ls`  
Attach screen:  
   `screen -x NameOfScreen`  
Exit screen:  
   `exit`  

9. Create html files that compile all the png images for easy viewing (step 8 in [`Instructions Freesurfer subcortical segmentation`](https://github.com/PennBBL/enigmaAnxiety/blob/master/Instructions%20Freesurfer%20subcortical%20segmentation.doc))  
   1. Use the script [`make_subcortical_ENIGMA_QC_webpage.sh`](https://github.com/PennBBL/enigmaAnxiety/blob/master/make_subcortical_ENIGMA_QC_webpage.sh)  
```
      cd /data/jux/BBL/projects/enigmaAnxiety/scripts/enigmaAnxiety/  
```  
```
      ./make_subcortical_ENIGMA_QC_webpage.sh /data/jux/BBL/projects/enigmaAnxiety/QC  
```  
To open the files (you need a fast internet connection to open these large html files):
```
      ssh -Y compute-0-0  
```  
```
      firefox /data/jux/BBL/projects/enigmaAnxiety/QC/ENIGMA_Subcortical_QC.html  
```  

10. Set anyone previously flagged with bad Freesurfer data (originally determined by Megan Quarmely and reproduced by Lauren Beard) to NA.  
    1. Use the script [`ExcludeFS.R`](https://github.com/PennBBL/enigmaAnxiety/blob/master/ExcludeFS.R) to do this for the `LandRvolumes.csv` using the variable `fsFinalExclude`.  
    2. Download the `LandRvolumes.csv` you just altered to your local environment so that you can open it with MS Excel. This will be saved in `Mac/Users/{Your account name}`  
```
      sftp {USERNAME}@chead.uphs.upenn.edu  
```  
```
      cd /data/jux/BBL/projects/enigmaAnxiety/figures/AllAnxTd/fsFinalExclude  
```  
```
      get LandRvolumes.csv  
```  

11. Perform quality checks using the png images you created and exclude poor segmentations (step 9 in [`Instructions Freesurfer subcortical segmentation`](https://github.com/PennBBL/enigmaAnxiety/blob/master/Instructions%20Freesurfer%20subcortical%20segmentation.doc))  
    1. Open `LandRvolumes.csv` in Excel.  
    2. Open the outlier log `/data/jux/BBL/projects/enigmaAnxiety/figures/AllAnxTd/outliers.log` with a text editor (emacs, gedit, etc).  
    3. Open the html webpage (created in step 9). Note: You need a fast internet connection to open these large html files.  
    4. Review outliers for each brain region.  
       1. Use the `Find` tool in firefox to easily navigate to the desired subject number in the html.  
       2. If the segmentation is poor, exclude it (change the value to 'NA' in `LandRvolumes.csv`).  
       3. See the pdf [`Attachment1_ENIGMA_ANXIETY_Subcortical_Instructions_QC_Example_Segmentations.pdf`](https://github.com/PennBBL/enigmaAnxiety/blob/master/Attachment1_ENIGMA_ANXIETY_Subcortical_Instructions_QC_Example_Segmentations.pdf) for examples of good and poor segmentations.  
    5. Go through all html files to finish QA, saving the `LandRvolumes.csv` as you go.  
    6. When you are done, upload `LandRvolumes.csv` to `/data/jux/BBL/projects/enigmaAnxiety/figures/AllAnxTd_QA`  
       1. NOTE: It must be saved as a .csv and not .xlsx  
```
      sftp {USERNAME}@chead.uphs.upenn.edu  
```  
```
      cd /data/jux/BBL/projects/enigmaAnxiety/figures/AllAnxTd_QA  
```  
```
      put LandRvolumes.csv  
```  

12. We only need to do quality checks for the AllAnxTd `LandRvolumes.csv` since it contains the data for all possible anxiety projects. Once this is done, use the script [`SubsetByDiag_afterQA.R`](https://github.com/PennBBL/enigmaAnxiety/blob/master/SubsetByDiag_afterQA.R) to subset the final QA'd `LandRvolumes.csv` by each group (panic, social anxiety, GAD, specific phobia, and TD).  

13. Rerun the histograms and summary stats on the QA'd `LandRvolumes.csv` for AllAnxTd_QA and each group separately  
    1. Copy [`enigma_plots.R`](https://github.com/PennBBL/enigmaAnxiety/blob/master/enigma_plots.R) into `/data/jux/BBL/projects/enigmaAnxiety/figures/AllAnxTd_QA`  
    2. To run the script, cd to that folder and type:  
```
    R --no-save --slave < enigma_plots.R  
```  

14. Do the same for Pan_QA, Soc_QA, Gad_QA, Sph_QA, and Td_QA. Look at the histograms before and after QA to confirm that QA did a good job.  

15. Rerun the outlier script to see if anything is still coming up as an outlier  
    1. Copy [`outlier_LandRvolumes.R`](https://github.com/PennBBL/enigmaAnxiety/blob/master/outlier_LandRvolumes.R) into `/data/jux/BBL/projects/enigmaAnxiety/figures/AllAnxTd_QA`  
    2. Cd to that folder and type:  
```
    R --no-save --slave < outlier_LandRvolumes.R > outliers.log  
```   

16. Send the QA'd data to the ENIGMA collaborator.  
    1. Zip the QA'd `LandRvolumes.csv`, updated histograms, and updated `SummaryStats.txt` for patients and controls separately:  
```
    cd /data/jux/BBL/projects/enigmaAnxiety/figures/Soc_QA  
```  
```
    tar -cvzf PNC_SAD_LandRvolumes.tar.gz *.png SummaryStats.txt LandRvolumes.csv  
```  
```
    cd /data/jux/BBL/projects/enigmaAnxiety/figures/Td_QA  
```  
```
    tar -cvzf PNC_TD_LandRvolumes.tar.gz *.png SummaryStats.txt LandRvolumes.csv  
```  
***

# Cortical data extraction <a name="cortex"></a>
This pipeline is adapted from the instructions: [Cortical instructions](https://github.com/PennBBL/enigmaAnxiety/tree/master/Cortical/201904_ENIGMA_ANXIETY_CORTICAL)

1. `01_extract.sh`
* This script extracts all the ROI data based on this list of subjects: `/data/jux/BBL/projects/enigmaAnxiety/subjectData/AllAnxTd_bblids_scanids.csv`

2. `02_QC.sh`
* This script runs `QC_PNG.m`, which generates a bunch of images in `/data/jux/BBL/projects/enigmaAnxiety/cortical_output/QC_cortical`
* Then it runs `ENIGMA_Cortical_QC_2.0/make_ENIGMA_QC_webpage.sh`, which combines all the images into a webpage.

We are NOT manually QCing the data. We can skip this time consuming step :) . 

3. `03_fsqc.sh`
* This is an irritating and slow step, but hopefully it will not need to be run again. It must be run from a machine that can use `tksurfer` graphics (i.e. not `chead`). It will open `tksurfer` twice for every subject and save images. The output lands in `/data/jux/BBL/projects/enigmaAnxiety/cortical_output/fsqcdir`.

4. `04_ENIGMA_plots_summary_stats.sh`
* This is less of a script and more of a series of steps to execute.
* The goal is to make histogram plots and summary statistics for all subjects, split by diagnosis.
*  You can read the steps in `04_ENIGMA_plots_summary_stats.sh`. They are also copied below

  1. Open SubsetByDiagnosis.R and run the relevant code for the anxiety group

  2. Create the subgroup directory if it doesn't already exist here: /data/jux/BBL/projects/enigmaAnxiety/cortical_output
     2a. Also add a 'figures' directory to the subgroup directory

  3. Go to the subgroup/figures directory and link (or copy) the csv file that was created by the R script   
     * The names should be "CorticalMeasuresENIGMA_ThickAvg.csv" and "CorticalMeasuresENIGMA_SurfAvg.csv"
*  Example (from panic): 
``` 
mkdir -p /data/jux/BBL/projects/enigmaAnxiety/cortical_output/Panic/figures . 
  cd /data/jux/BBL/projects/enigmaAnxiety/cortical_output/Panic/figures . 
  ln -s ../../CorticalMeasuresENIGMA_ThickAvg_Panic.csv CorticalMeasuresENIGMA_ThickAvg.csv 
  ln -s ../../CorticalMeasuresENIGMA_SurfAvg_Panic.csv CorticalMeasuresENIGMA_SurfAvg.csv  
```
  4. Then run the following command from within the figures directory: 
```  R --no-save --slave </data/jux/BBL/projects/enigmaAnxiety/scripts/Cortical/ENIGMA_CortexROI_plots.R ```

 This will generate a bunch of histogram figures.
