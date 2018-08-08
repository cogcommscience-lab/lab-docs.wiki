# Introduction

This page includes a non-exhaustive list of shell commands that you might find useful. It was originally compiled by Michael 
Mangus, but has been added to over the years. If there is something you are trying to do in a terminal shell, this is a great 
place to start looking for tips.

## How to multiply a terminal session

Tmux is a great resource. It keeps a terminal session active, even if you flip the lid closed on your laptop. This is great if 
you are trying to run an analysis on a remote machine. Also lets you set up a session and keep it configured just the way you 
like it. There are a number of ways you can customize a tmux session, but the basic commands to start one are:

```$ tmux new-session -t sessionname```

If you close your terminal, you can always reattach to the tmux section:

```$ tmux attach -t sessionname```

The tmux session will persist until you (a) turn off the machine where you initiated the session (e.g., the remote machine), 
or (b) kill the session. To kill a session, enter:

```$ tmux kill-session -t sessionname```
