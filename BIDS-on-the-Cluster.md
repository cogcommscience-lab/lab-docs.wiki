# Running BIDS Apps on the Unity Cluster (scom-marr)

BIDS [Gorgolewski et al., 2016, Nature Scientific Data](https://www.nature.com/articles/sdata201644)is a relatively new data structure designed to increase data sharing and replication among fMRI datasets. This data stricture also has streamlined data analysis, and there are many new [BIDS Apps](https://bids-apps.neuroimaging.io/) that use the latest and best tools for data processing and analysis. Our lab is committed to using BIDS on all new datasets. This wiki page explains how to use BIDS Apps on your local workstation or the lab cluster. A BIG thank you to the MemoLab for their [helpful documentation](http://www.thememolab.org/resources/2018/02/05/running-bidsapps-on-cluster/).

## How to run FMRIPREP

* For testing, your local workstation needs [Docker](https://docs.docker.com/install/linux/docker-ce/ubuntu/#install-docker-ce-1). You may want to increase the default memory settings. NB: This may already be installed on your workstation. Check.
* Pull the latest version of fmriprep `docker pull poldracklab/fmriprep:latest`
* Our cluster cannot directly run Docker. It uses Singularity. You will need to create a singularity image and upload it to scom-marr. Follow the directions for [Singularity < 2.5](https://fmriprep.readthedocs.io/en/latest/installation.html#singularity-container). Our cluster has a more modern Singularity install, but the directions for versions > 2.5 don't work. We'll solve this problem later.
* Copy the image to scom-marr.
* You'll need a FreeSurfer [license file](https://surfer.nmr.mgh.harvard.edu/fswiki/License). We already have one at `/fs/project/huskey.29/freesurfer`. NB: you only need this license if you want to include FreeSurfer processing in your fmriprep pipeline (takes a long time to process, may not need it always).
* Your dataset must be BIDS compliant. We use [heudiconv](https://github.com/nipy/heudiconv) for this.
* Now, ssh into scom-marr. Be SURE to establish a tmux session. NB: For details on how to use the Unity cluster, see [the documentation](http://u.osu.edu/unitycompute/).
* Create a .pbs file that looks something like what you see below. Be sure to update the paths and preamble.
	```
	#!/bin/bash 
	#PBS -l walltime=240:00:00
	#PBS -l nodes=1:ppn=48:huskey,mem=480gb
	#PBS -N i_am_a_helpful_job_name
	#PBS -j oe
	#PBS -m abe -M myemail@osu.edu

	#COMMANDS TO RUN
	module load singularity
	singularity run --cleanenv /fs/project/huskey.29/flow_dynamic/singularity_images/poldracklab_fmriprep_1.1.6-2018-09-10-bbfd4f056a5b.img /fs/project/huskey.29/flow_dynamic/bids_nii/ /fs/project/huskey.29/flow_dynamic/fmriprep_output/ participant --participant-label 005 006 007 008 009 011 012 013 014 015 016 017 018 019 020 021 022 023 024 025 026 028 029 030 031 032 033 034 035 036 037 039 040 041 042  -w /fs/project/huskey.29/flow_dynamic/fmriprep_work --nthreads 48 --fs-license-file /fs/project/huskey.29/freesurfer/license.txt --t2s-coreg --use-aroma --output-space {T1w,template}
	```

* Now, submit your job with: `$ qsub new_pbs_file_i_just_made.pbs`

The above should run all subjects from 005-042. Note, you can make some fancier arrays, but this can get tricky in instances where there are missing subjects, like above. If you want, each subject can be space separated, and you do not need to include `sub`, only the zero-padded number.

This will take a while to run. Once it is done, check your work!

# How to run MRIQC

* As with fmriprep, your local workstation needs [Docker](https://docs.docker.com/install/linux/docker-ce/ubuntu/#install-docker-ce-1).
* Get mriqc locally by running: `$ docker run -it poldracklab/mriqc:latest --version`
* You need to make a singularity image of mriqc, just like fmriprep. To do this, run something like:
	```
	docker run --privileged -t --rm \
	-v /var/run/docker.sock:/var/run/docker.sock \
	-v /host/path/where/to/output/singularity/image:/output \
	singularityware/docker2singularity \
	poldracklab/fmriprep:<version>
	```

	NB: Be sure to update the output path. Also, you'll get the latest mriqc version by running the local docker command.

* Copy the image to scom-marr
* Make sure your dataset is BIDS compliant
* Now, ssh into scom-marr. Be SURE to establish a tmux session. NB: For details on how to use the Unity cluster, see [the documentation](http://u.osu.edu/unitycompute/).
* Create a .pbs file that looks something like what you see below. Be sure to update the paths and preamble.

	```
	#!/bin/bash
	#PBS -l walltime=240:00:00
	#PBS -l nodes=1:ppn=48:huskey,mem=480gb
	#PBS -N ccs_lab_mriqc_flow_dynamic
	#PBS -j oe
	#PBS -m abe -M name.#@osu.edu

	#COMMANDS TO RUN
	module load singularity
	singularity run --cleanenv /fs/project/huskey.29/flow_dynamic/singularity_images/poldracklab_mriqc_0.14.2-2018-08-21-0f8229583796.img /fs/project/huskey.29/flow_dynamic/bids_nii/ /fs/project/huskey.29/flow_dynamic/mriqc_output/ participant --participant-label 005 006 007 008 009 011 012 013 014 015 016 017 018 019 020 021 022 023 024 025 026 028 029 030 031 032 033 034 035 036 037 039 040 041 042 -w /fs/project/huskey.29/flow_dynamic/mriqc_work/ --n_procs 
	```
* submit your job with: `$ qsub new_pbs_file_i_just_made.pbs`

When this is finished, you can run a group-level report (helpful, and quick to run) with a .pbs file that looks like this:

	```
	#!/bin/bash
	#PBS -l walltime=240:00:00
	#PBS -l nodes=1:ppn=48:huskey,mem=480gb
	#PBS -N ccs_lab_mriqc_flow_dynamic
	#PBS -j oe
	#PBS -m abe -M name.#@osu.edu

	#COMMANDS TO RUN
	module load singularity
	singularity run --cleanenv /fs/project/huskey.29/flow_dynamic/singularity_images/poldracklab_mriqc_0.14.2-2018-08-21-0f8229583796.img /fs/project/huskey.29/flow_dynamic/bids_nii/ /fs/project/huskey.29/flow_dynamic/mriqc_output/ group -w /fs/project/huskey.29/flow_dynamic/mriqc_work/ --n_procs 48
	```

* NB: You can specify the individual and group analysis into one pbs file if you would like. Follow [these directions](https://mriqc.readthedocs.io/en/stable/running.html).
