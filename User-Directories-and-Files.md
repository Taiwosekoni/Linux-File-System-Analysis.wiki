In the previous task, we identified a backdoor account that the attacker created and gained access to. However, we should take a step back and determine how the attacker got the privileges to create that account in the first place. To expand our investigation into the system's users and groups, we should also look into each user's personal directory, files, history, and configurations.

User Home Directories

User home directories in Linux contain personalised settings, configurations, and user-specific data. These directories are typically located under the /home directory and are named after the corresponding usernames on the system. Recall viewing the /etc/passwd file and identifying various users and their home directories.

We can list out the home directories with a simple ls -l command:

Hidden Files

Hidden files, identified by a leading dot in their filenames, often store sensitive configurations and information within a user's home directory. By default, we cannot list out these hidden files using ls. To view them, we need to provide the -a argument, which will include all entries starting with a dot.

To list out the hidden files within Jane's home directory, run:
Some common files that would be of interest during an investigation include:

.bash_history: This file contains a user's command history and can be used to show previous commands executed by the user.
.bashrc and .profile: These are configuration files used to customise a user's Bash shell sessions and login environment, respectively.
Additionally, we can look at other files and directories of interest, like browser profiles and the .ssh directory.

SSH and Backdoors

The .ssh directory is a susceptible area containing configuration and key files related to SSH connections. The authorized_keys file within the directory is critical because it lists public keys allowed to connect to a user's account over SSH.

If a malicious user gains unauthorised access to a system and wants to persistently access another user's account (for example, Jane's account) by adding their public key to the authorized_keys file, we can potentially uncover artefacts that hint at these actions.

First, navigate to the .ssh directory within Jane's home folder. From here, we can run an ls -al to list the contained files:
