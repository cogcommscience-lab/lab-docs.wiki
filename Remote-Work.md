# Connect to Zoom

As a member of the College of Letters and Science, you have access to a Zoom Pro license. You can request a Pro license using [this form](https://ucdavis.co1.qualtrics.com/jfe/form/SV_0BRcZyRTZ9iuw2p). A Zoom Pro license will allow for meetings up to 300 people with no time limits, and enable a variety of advanced features.

Alternatively, any College employee (with an active UCPath appointment) can log in with their UC Davis credentials and get a basic (free) account at https://ucdavisdss.zoom.us/.  A free account will allow for unlimited one-to-one meetings, such as virtual office hours, tutoring, etc.  The free account will also allow for multi-person meetings (i.e., more than two people, up to 100 people) up to 40 minutes long.  However, the free account does NOT include many of the advanced features, such as recording the Zoom call.

To Access Zoom, follow these steps:

Navigate to: https://ucdavisdss.zoom.us

From that page, click the "Sign In" button, then log in with your UC Davis credentials.
If you run into problems signing in, please contact lshelp@ucdavis.edu.

If you have downloaded and installed the Zoom client and are logging in from within the Zoom client:

1. Open the Zoom application and click the "Sign In with SSO" button.
2. Click on "I know the company domain" and Type "ucdavisdss" in the box, then click continue.
3. The UC Davis ADFS login screen will open in your browser, where you can log in with your UC Davis credentials.

For information on how to use Zoom for teaching, please see the "Zoom Web Conferencing" section on this page:

https://keepteaching.ucdavis.edu/teach

# How to work with Jupyter notebook [remotely](https://amber-md.github.io/pytraj/latest/tutorials/remote_jupyter_notebook)

1. On the lab workstation, move to the dir where your notebook is at.

2. Start a tmux session with `tmux new -s jupyter_notebook`

3. In the tmux session, start jupyter notebook with `jupyter notebook --no-browser --port=8889`. And you should leave the tmux session running.

4. On your local machine, connect to the jupyter notebook with `ssh -N -f -L localhost:8888:localhost:8889 <username>@<your_remote_host_name>`

5. Then you should see something like:

 `The Jupyter Notebook is running at: http://localhost:8889/?token=<this is the token that you should copy>` And copy the token.

6. Open a browser page on your local machine, and type in `localhost:8888`

7. Paste the token when asked to type in. Then you should be connected to the remote jupyter notebook server and ready to run scripts. 

