The [Hive](https://hpc.ucdavis.edu/clusters) cluster replaced the [[Peloton]] cluster. It is a modern cluster with many helpful features. This page will continue to be updated as our lab begins migrating from Peloton to Hive.


# Where to Get Help

If you are stuck and need help, check out the [HPC Documentation](https://docs.hpc.ucdavis.edu/). This extensive resource can help you troubleshoot many issues you might encounter. These links are also useful:

- For common issues and questions, see the [HPC FAQ](https://hpc.ucdavis.edu/faq)
- To learn about Linux commands and scripts, see the [HPC Help Docs](https://hpc.ucdavis.edu/helpdocs)
- Data Science Training tutorials, see this [GitHub Repo](https://ngs-docs.github.io/2021-august-remote-computing/index.html)
- Need more help. Open a ticket by emailing [hpc-help@ucdavis.edu](mailto:hpc-help@ucdavis.edu?subject=Support%20Request%3A%20Hive)


# How to Access the Free-Tier on Hive

## How to Make an Account on Hive

Any faculty member, grad student, or other researcher may sign up for an account on the new Hive computing cluster, which is managed by the [High Performance Computing Core Facility](https://hpc.ucdavis.edu/) (HPC CF) under the [Office of Research](https://research.ucdavis.edu/). There is a generous free tier of service on Hive that is available to anyone, and people who need computing power beyond the free tier can pay reasonable [recharge rates](https://hpc.ucdavis.edu/rates) for additional compute and storage.

To sign up for an account on Hive:

1. Visit (https://hippo.ucdavis.edu/) and log in with your UC Davis credentials.
2. Select the HIVE cluster
3. Select `publicgrp` as your sponsor—this is the free tier.
    * You will need to make a SSH key. Follow [these steps](https://hpc.ucdavis.edu/faq/access-to-hpc#ssh-key) to make one.

You will receive an email once your account is provisioned.

## How to Sign Into Hive

There are two primary ways to access Hive:
1. Command Line: Logging in via SSH to hive.hpc.ucdavis.edu, and log in with your UC Davis credentials.
    * To log in from a terminal: `$ ssh <username>@hive.hpc.ucdavis.edu`
    * Be sure to replace <username> with your kerberos name
    * This requires you to have set up a ssh key
2. Open OnDemand* (GUI; web-based): Visit (https://ondemand.hive.hpc.ucdavis.edu/), and log in with your UC Davis credentials.

*[Open OnDemand](https://openondemand.org/) is an exciting new service that makes many computational research tools, backed by a high-performance computing cluster, available directly in your web browser. Currently, you can access JupyterLab (Python environment), RStudio (R environment), and a standard Linux Desktop environment.
