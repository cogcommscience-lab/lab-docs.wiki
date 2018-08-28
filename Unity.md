# Working with Unity

Our lab uses the [Unity cluster](http://u.osu.edu/unitycompute/) for jobs with big computational demands. We have one node on 
Unity (scom-marr) with 24 cores/48 threads and 512GB of RAM. This node is dedicated for lab use and no one else can use it 
unless we grant access. There are [other nodes on Unity](http://u.osu.edu/unitycompute/unity-compute-nodes/), and we can 
access them if there is a need (we might have to wait for other people's jobs to finish). Getting access to these nodes 
requires an email to asctech@osu.edu with "Unity" in the subject line.

Unity is a High-Performance Computing (HPC) environment that is modeled off the Ohio Super Computing Center (OSC). Both have 
good documentation on how to work in a HPC environment and you will find answers to most of your questions in the [Unity 
documentation](http://u.osu.edu/unitycompute/introduction-to-unity/) or [SOC 
documentation](https://www.osc.edu/resources/getting_started). In fact, since Unity and OSC use the same scheduler, your code 
should work on either environment. So, if you have a really big job, lets talk about scheduling it on OSC (we get so many free 
hours a year).

This guide does not detail how to get started on Unity since that is already well detailed in the Unity docs. Instead, this 
provides some quick guidelines on how to schedule jobs on Unity. It uses FSL jobs as an example, but other jobs using 
different programs (e.g., Matlab, R, Python) are also possible.

## Some Important Notes about Working in Unity

1. It is best to submit your jobs from the head node, and not by qsub -I into the scom-marr node.

2. To request scom-marr, your `.pbs` script must include a call to `huskey` e.g.,:

	```#PBS -l nodes=1:ppn=1:huskey,mem=16000mb```

3. If you are using FSL for registration, be sure to change your scripts so that they reference the correc location of the 
T1 standard brain on Unity: `/usr/local/src/fsl/data/standard/MNI152_T1_2mm_brain.nii.gz`

4. If you want to submit a batch of `.pbs` scripts all at once, `cd` into the directory containing those scripts. You can then 
enter the following command, which will submit ALL `.pbs` scripts in that directory to Unity:

	```$ find /fs/project/huskey.29/ncof/main/glm_out/cluster_testing/pbs -name "*.pbs" -type f -print | xargs -n 1 qsub```

	For more advice on using `xargs` see 
[here](https://www.cyberciti.biz/faq/linux-unix-bsd-xargs-construct-argument-lists-utility/) and 
[here](https://en.wikipedia.org/wiki/Xargs).

5. For a quick list of commands on running your job, see 
[here](http://www.physics.ohio-state.edu/TWiki/bin/view/PhysicsComputingHelp/ClusterComputing)

6. How to delete all jobs for a user:

	```$ qselect -u <username> | xargs qdel```

7. Having trouble with Unity? Need software installed? Submit an email ticket to asctech@osu.edu being sure to include 
"Unity Cluster" in the email subject line.


8. Where are my output files (e.g., std out/in)?

	```~/$QSUBSUMITDIR/myjobname.oJOBID/```
