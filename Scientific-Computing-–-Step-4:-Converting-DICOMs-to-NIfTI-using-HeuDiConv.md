# Why This Matters

Before we can analyze fMRI data, we need to convert it from the raw medical imaging format (DICOM) into the standardized neuroimaging format (NIfTI). This process is crucial because:

* DICOM files are designed for medical use and include a lot of metadata that we don’t need for analysis.
* NIfTI files are the standard format for fMRI data analysis, supported by all major neuroimaging software (e.g., fMRIPrep, MRIQC, AFNI, SPM, FSL).
* Standardized conversion ensures that our data is properly organized for preprocessing pipelines like fMRIPrep, improving reproducibility and collaboration.

In this training, you'll learn how to use HeuDiConv, a powerful and flexible tool for converting raw DICOMs to BIDS-formatted NIfTI files. While HeuDiConv can be frustrating to use at first, it provides essential control over how data is structured and labeled.

Seriously, Heidiconv is powerful, but a giant pain in the neck. I've tried to take a lot of the pain out of using it. But, just so you get an idea... here's a meme I made at 2am many years ago after struggling to get my heudiconv code to work.

![heudicomv_meme](https://github.com/user-attachments/assets/aa96c561-5e1c-4254-a6ec-72ebda71d77c)

# Step 1: Read the HeuDiConv Documentation (~1 Hour)

Before diving into the hands-on portion, take some time to read about how HeuDiConv works.

Read: [HeuDiConv Documentation](https://heudiconv.readthedocs.io/en/latest/)

* Focus on the Basic Usage and Command-Line Interface sections.
* Skim the BIDS structure section to understand how files are organized after conversion.
* If you run into unfamiliar terms, don’t stress—you’ll understand them better once you start working with actual data.

# Step 2: Practice Converting Data (~2 Hours)

## Accessing the Training Data
For this practice session, you will convert the DICOMs for one participant stored on the lab server. This training can be done on your laptop, but you'll need Docker installed and you'll need to do a lot of troubleshooting. Easier is to do it on a lab workstation.

The training data are located at:
`/mnt/ccsl_nas/heudiconv_training`

Start by reading the README.txt file in that directory. It will guide you through all the steps. The code is heavily commented, which makes it look messy. But the goal is to make things really explicit.

# Step 3: Check Your Work (~30 Minutes)

Navigate through your new directories. See how the data are structured. Try to open files and get a sense for what is in them. These are the raw data you will now start working with extensively.

Use fsleyes to look at an image:

` $ fsleyes sub-005_task-game_run-01_bold.nii.gz`

# Step 4: OPTIONAL Install FSL on your laptop (~1 Hour)

FSL is a major fmri software package that our lab uses extensively. It is already installed on the lab workstations. But you might want it on your laptop, especially if you plan to work from home sometimes. To install FSL, follow [these directions](https://fsl.fmrib.ox.ac.uk/fsl/docs/#/).

