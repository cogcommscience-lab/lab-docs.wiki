You are planning your first EEG Study! That's great! These studies give us insights into brain responses and cognitive processes that are often unobservable via behavior or self report. To make sure your EEG study is successful, and prevent you from wasting a lot of time and money, there are several things you need to learn.

## Getting Started
The first thing you need to do is learn the basics of EEG, the event related potential (ERP), and ERP data cleaning and analysis. Steve Luck has prepared two fantastic resources for doing this.
* Bootcamp: [Virtual ERP Boot Camp: Introduction to ERPs](https://courses.erpinfo.org/courses/Intro-to-ERPs)
* Fee Textbook: [Applied Event-Related Potential Data Analysis](https://socialsci.libretexts.org/Bookshelves/Psychology/Biological_Psychology/Applied_Event-Related_Potential_Data_Analysis_(Luck))

Completing these will take a fair amount of time. But, once you are done, you'll have a foundation for how to design an ERP study and conduct an ERP analysis.

A slow but steady pace is copied below, although this can be done more rapidly, too:

* Week 1
    * Bootcamp: Chapters 1 and 2
    * Book: Chapter 1
* Week 2
    * Bootcamp: Chapter 2
    * Book: Chapters 2 and 3
* Week 3
    * Bootcamp: Chapter 3
    * Book: Chapters 4 and 5
* Week 4
    * Bootcamp: Chapter 4
    * Book: Chapters 6 and 7
* Week 5
    * Bootcamp: Chapter 5
    * Book: Chapters 8 and 9
* Week 6
    * Bootcamp: Chapter 6
    * Book: Chapter 10
* Week 7
    * Bootcamp: Chapters 7 and 8
    * Book: Chapter 11


## Troubleshooting: ERPLab Install, Setting Path on Linux

### Launching Matlab on a Lab Workstation

Follow [these directions](https://github.com/cogcommscience-lab/lab-docs/wiki/Symbolic-Links-and-PATH#how-do-i-get-matlab-to-run) to launch Matlab on your workstation. Bonus points if you follow the directions on that page for adding Matlab to PATH.

### ERPLab Install Issues

ERPLab installs just fine on macOS following the instructions in the open source textbook. However, it runs into challenges when installing on Windows or Linux systems. To resolve this issue, and ONLY AFTER EEGLAB is installed, follow these steps:
* Download the latest version of ERPLAB here: https://github.com/ucdavis/erplab. Scroll down and you should see the icon for “Download zip”.
* Extract the erplabXX.XX zip file
* On your computer, navigate to where you installed EEGLAB, specifically the `eeglab_current` directory. From that directory, open the directory for the latest version of ERPLAB (e.g., `eeglabYY.YY`).
* Then open the `plugins` directory
* Create a new directory called `erplab`
* Move/copy all the files from the `erplabXX.XX` directory (probably in your Downloads directory) to the newly created `erplab` directory.
* Restart Matlab and add the `erplabXX.XX` directory to PATH by clicking "Set Path" and "Add Folder" (DO NOT ADD WITH SUBFOLDERS). Be siure to save your work
* Restart Matlab. ERPLab should now be accessible after starting EEGLAB.

### Setting Path on Linux

If you try to add directories to Matlab's PATH, and get an error, it is almost certainly a permissions error. To solve this:
* Open a terminal
* Enter this command `cd /usr/local/matlab/R2024A/toolbox/local`
* Enter this command `sudo chmod 777 pathdef.m`
* Restart Matlab
* You should now be able to save to PATH in Matlab
* If you don't understand why this works, please revisit the [File Permissions in Unix (~15 minutes)](https://github.com/cogcommscience-lab/lab-docs/wiki/Scientific-Computing-%E2%80%90-Step-1:-Learning-to-Program#step-2-training-18-hours-total) training