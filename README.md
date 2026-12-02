# **Ubuntu Linux Command Line & Git Exam**

This exam tests practical Ubuntu terminal skills, progressing from basic commands to advanced Linux administration, file permissions, Git workflows, and troubleshooting.

The emphasis is on understanding commands and solving real-world engineering problems rather than memorizing syntax.

**Instructions:** Write the actual terminal command for every practical question. Multiple commands are allowed unless otherwise specified. For troubleshooting questions, explain the cause and provide a solution.

Use a temporary workspace for practical testing. Do not experiment with destructive commands or permission changes on system directories or important repositories.

## **Section A — Basic Linux commands**

10 questions · 10 marks

**Q1.** Display your current working directory.

```
pwd
```

**Q2.** List all files in the current directory, including hidden files, with their permissions, sizes and ownership.

```
ls -a -l
```
Markdown: Open PreviewkMarkdown: Open Preview
**Q3.** Create the following directory structure using a single command.
```
mkdir -p robot_ws/src/navigation robot_ws/src/localization robot_ws/config robot_ws/logs
```
robot_ws/\
&#x20;   ├── src/\
&#x20;   │   ├── navigation/\
&#x20;   │   └── localization/\
&#x20;   ├── config/\
&#x20;   └── logs/

**Q4.** Create three empty files using a single command:

```
touch main.cpp config.ymal README.md
```

- `main.cpp`
- `config.yaml`
- `README.md`

**Q5.** Copy the entire `robot_ws` directory into a directory called `backup`.

```
mkdir backup
cp -r robot_ws backup

```

**Q6.** Rename `config.yaml` to `robot_config.yaml`.

```
mv config.ymal robot_config.yaml
```

**Q7.** Display the last 20 lines of `system.log`.

```
tail -n 20 system.log
```

**Q8.** Display the absolute path of the Python 3 executable that your shell would run

```which python3```

**Q9.** What is the difference between these commands?

```
cd / # that goes to the root directory
cd ~ # goes to the home directory 
cd .. # goes a step back
cd - # goes to the directory that you were working on
```

**Q10.** Display the manual and usage information for the `chmod` command.

## **Section B — Intermediate Linux commands**


10 questions · 15 marks

**Q11.** Find all `.cpp` files inside your home directory, including its subdirectories.

``` find ~ -name "*.cpp" -type f```

**Q12.** Search recursively for the word `ERROR` inside all `.log` files in a directory, ignoring case.

```grep -ri -- include"*.log" " ERROR"  ~/robot_ws/logs```

**Q13.** Count the number of lines containing `WARNING` in `robot.log`.
```grep -c "WARNING robot.log ```

**Q14.** Explain the difference between:

```
echo "Robot started" > robot.log #that delets hte previously written data and replace it
echo "Robot started" >> robot.log #appen with Robot started
```

**Q15.** Execute a command and save its standard output and standard error into two separate files.

```
python3 navigation.py > output.log 2> errors.log
```

Expected output files:

`output.log` and `errors.log`

**Q18.** Display the available disk space and the total size of the `robot_ws` directory in human-readable format.

```
df -h
du -sh robot_ws
```

**Q19.** Compress the `robot_ws` directory into `robot_backup.tar.gz`, then write the command to extract it.
```
tar -czvf robot_backup.tar.gz robot_ws
tar -xzvf robot_backup.tar.gz
```

**Q20.** Explain the purpose of each symbol and give an example.

| Symbol   | Purpose |
| -------- | ------- |
| `\\|`    | ?       |
| `&&`     | and       |
| `\\|\\|` | ?       |
| `&`      | Runs he command in the back ground so        |
| `*`      | for maching characters       |
| `$`      | reads the value in a parameter       |

## **Section C — Advanced Linux commands**

10 questions · 20 marks

**Q21. Finding large files**

Find all regular files larger than 500 MB inside `/home` and display their paths without displaying permission-denied errors.

```
find /home -type f -size +500M 2>/dev/null
```
**Q22. Advanced filtering**

You have the following file, `robots.txt`:

```
robot1,active,80
robot2,inactive,30
robot3,active,95
robot4,active,65
robot5,inactive,20
```


Using terminal commands, display only the names of active robots whose battery level is greater than 70.

Expected output:

```
robot1
robot3
```

```awk -F',' '$2 == "active" && $3 > 70 {print $1}' robots.txt ```'
Note this answer is AI generated
**Q25. Symbolic and hard links
Consider:

```
touch original.txt
ln original.txt hardlink.txt
ln -s original.txt symlink.txt
rm original.txt
```

Which links will still work after deleting the original file? Explain why and describe the relationship between links and inodes.
The hardlink.txt will keep working

**Q26. Network troubleshooting**

A ROS 2 application cannot communicate with another computer on the same network.

Write commands to check the local IP address, network interfaces, remote host connectivity, routing table and listening TCP/UDP ports.

TBH IDK and I don't want to past from AI 

**Q27. Find and delete**

Write a command to find all `.log` files older than seven days inside `~/robot_ws/logs`.

First display the matching files, then write a separate command to delete them.

```
find ~/robot_ws/logs -type f -name "*.log" -mtime +7
find ~/robot_ws/logs -type f -name "*.log" -mtime +7 -delete
```

**Q28. System resources**

Your Ubuntu computer becomes extremely slow while running Gazebo.

Write commands to identify:

- CPU consumption per process.
- RAM consumption per process.
- Available memory.
- GPU utilization (NVIDIA).
- Disk usage.
- The five processes consuming the most memory.

```
top
ps aux --sort=-%cpu
ps aux --sort=-%mem
free -h
nvidia-smi
df -h
ps aux --sort=-%mem | head -n 6
 ```
**Q29. Bash scripting**

Write a Bash script that checks whether a directory called `robot_ws` exists in the current working directory.

```
#!/bin/bash
if [ -d robot_ws ]; then
    tar -czf robot_ws_backup.tar.gz robot_ws
else
    echo "robot_ws not found"
    exit 1
fi
```

If it exists, create a compressed backup containing the current date in its filename. Otherwise, print an error message and return a nonzero exit status.



**Q30. Command analysis**

Explain every component of this command and its final output:

```
ps aux | sort -nrk 3 | head -n 5
```

ps aux gets runing proccesses, pipe sends it to sort, -nrk 3 sorts hi to low by col 3 (cpu). change 3 to 4 for memry and head -n 5 just shows first 5 lines (header + top ones, or use 6 if u want more).

How would you modify it to sort by memory usage instead of CPU usage?
```ps aux | sort -nrk 4 | head -n 5```

## **Section D — Linux permissions and ownership**

Very hard

10 questions · 25 marks

**Q31. Understanding permissions**

You execute `ls -l` and obtain:

-rwxr-x---

Owner

# **rwx**

Value = 0b111 = 7 

Group

# **r-x**

Value = 0b101 = 5

Others

# **---**

Value = 0

Owner: ahmed · Group: robotics · File: launch.sh

Answer the following:

a. What does each permission mean?

r : it can be read 
w : you can write and modifiy it 
x : you can excicute it 

b. Can a member of the `robotics` group modify the file?
No he can't

c. Can another user outside the group execute it?
No

d. What is the numerical representation of these permissions?
They are written in binary.

**Q32. Permission conversion**

Complete the following table.

| Numeric permission | Symbolic permission |
| ------------------ | ------------------- |
| `755`              | rwxr-xr-x                 |
| `644`              | rw-r--r--                   |
| `700`              | rwx------                   |
| `640`              | rw-r-----                   |
|  770  | `rwxrwx---`         |
| 640          | `rw-r-----`         |
| 555            | `r-xr-xr-x`         |
| 600            | `rw-------`         |

**Q33. Setting specific permissions**

A file called `controller.py` must have the following permissions:

| User   | Read | Write | Execute |
| ------ | ---- | ----- | ------- |
| Owner  | Yes  | Yes   | Yes     |
| Group  | Yes  | No    | Yes     |
| Others | Yes  | No    | No      |

Write two commands to achieve this:

a. Using numerical permissions.
``chmod 754 controller.py``
b. Using symbolic permissions.
``chmod u=rwx,g=rx,o=r controller.py``
**Q34. Modifying existing permissions**

A file currently has permission `644`.

Without using numerical permissions:

a. Add execute permission to the owner.
```chmod u+x <filename>```
b. Remove read permission from others.
```chmod o-r <filename>```
c. Add write permission to the group.
```chmod g+w <filename>```
d. What is the final numerical permission after all three operations?
760
**Q35. Ownership and groups**

A directory has the following ownership:

```
drwxr-x--- root root robot_ws
```

You have a user called `developer` and a group called `robotics`.

Write commands to:

a. Change the owner to `developer`.
```sudo chown developer robot_ws```
b. Change the group to `robotics`.
```sudo chgrp robotics robot_ws```
c. Apply ownership changes recursively.
```sudo chown -R developer:robotics robot_ws```
d. Add `developer` to the `robotics` group without removing existing group memberships.
```sudo usermod -aG robotics developer```
e. Verify that the user belongs to the group.
```groups developer```

**Q36. Directory permissions**

Consider the following directory:

```
drwxr--r-- ahmed robotics workspace
```

A member of the `robotics` group attempts to execute:

```
cd workspace
```

They receive:

```
Permission denied
```

Explain why this happens even though they have read permission.
they can read but can't exicute 

Explain what read, write and execute permissions mean for a directory compared with a regular file.
in file you can read, wirte and excute the file. but in directory r means that you can have the filenames insdie the directory listed without nessesry seeing what in them. w means that you can Create, rename or delete files in the directory. 
X means that you can enter the directory and access files or subdirectoreid by name along that path
**Q37. Recursive permission challenge**

You have the following project:

robot_ws/\
&#x20;   ├── src/\
&#x20;   │   ├── main.cpp\
&#x20;   │   └── controller.cpp\
&#x20;   ├── config/\
&#x20;   │   └── params.yaml\
&#x20;   └── scripts/\
&#x20;       ├── start.sh\
&#x20;       └── stop.sh

Configure permissions according to these requirements:

| Type                     | Required permission |
| ------------------------ | ------------------- |
| All directories          | `755`               |
| Regular non-script files | `644`               |
| Shell scripts            | `755`               |

Write commands that work regardless of how many nested directories or files exist.

Why would the following command be inappropriate?



```
chmod -R 755 robot_ws
```

Running chmod -R 755 robot_ws applies 755 (rwxr-xr-x) to every file and subdirectory blindly. That makes non-script files like main.cpp, controller.cpp, and params.yaml executable (x bit set) when they should be 644 (rw-r--r--).

**Q38. Understanding umask**

A user executes:

```
umask 027
touch test.txt
mkdir test_dir
```

Assuming normal file creation modes and no inherited ACLs:

a. What is the permission of `test.txt`?
-rw-r-----
b. What is the permission of `test_dir`?
drwxr-x---
c. Why are the permissions different?
files starts wiht 666 and directories start wiht 777 
d. How would you configure the default permissions so that only the owner has access?
umask 077
**Q39. Special permissions**

Explain the following special Linux permissions:

| Permission | Numeric value | Purpose |
| ---------- | ------------- | ------- |
| SUID       | `4000`        | Runs an executable file with the permissions of the file's owner       |
| SGID       | `2000`        | ?       |
| Sticky bit | `1000`        | On a shared directory, restricts file deletion or renaming so only the file's owner, the directory's owner. or root can remove/rename itms inside it.       |

Then explain these permission outputs:

```
-rwsr-xr-x
drwxrwsr-x
drwxrwxrwt
```

Why does `/tmp` normally have the sticky bit enabled?

**Q40. Shared engineering workspace**

You are managing a robotics engineering team.

There are three users:

`ahmed`, `omar`, `sara`

Create a shared directory:

```
/opt/robot_project
```

Requirements:

- All three users belong to the `robotics` group.
- All three can read, create and modify ordinary shared project files.
- Other users cannot access the directory.
- Newly created files inherit the `robotics` group.
- Newly created ordinary files are group-writable by default.
- New subdirectories remain accessible to the team.

Write all required administration commands. Consider ownership, SGID and default ACLs.

```

sudo groupadd -f robotics
sudo usermod -aG robotics ahmed
sudo usermod -aG robotics omar
sudo usermod -aG robotics sara

sudo mkdir -p /opt/robot_project
sudo chown -R root:robotics /opt/robot_project
sudo chmod 2770 /opt/robot_project

sudo setfacl -R -m g:robotics:rwX /opt/robot_project
sudo setfacl -R -d -m g:robotics:rwX /opt/robot_project
sudo setfacl -R -d -m o::--- /opt/robot_project
```
## **Section E — Git and real-world troubleshooting**

10 questions · 30 marks

**Q41. Git fundamentals**

Explain the differences between the following four areas.

**Working directory**
The actual files and folders on your computer you edit right now.
Which Git command?
git add
**Staging area**
The index/waiting room where you mark changes before commiting them (though somtimes people confuse it with the working folder).
Which Git command?
git commit -m "Update project files"
**Local repository**
The git database on your machine that stores commited snapshots and history.
Which Git command?
git push origin main
**Remote repository**
The shared copy hosted on a server like GitHub where teams push and pull code.
Write the commands required to transfer changes from the working directory to the remote repository.

**Q42. Git repository setup**

You have an existing project in `~/robot_ws`.

Write commands to:

a. Initialize a Git repository.
```git init```
b. Configure your Git username and email.
```git config user.name "Sulaiman_Khalaf"```
```gitconfig user.email "sulimankhalaf99@gmai.com```
c. Stage all files.
```git add.```
d. Create your first commit.
```git commit -m "Initial commit for robot_ws"```
e. Rename the current branch to `main`.
```git branch -M main```
f. Connect it to a remote GitHub repository.
```git remote add origin https://github.com/username/repo-name.git```
g. Push the branch and configure upstream tracking.
```git push -u origin main```
**Q43. Branch management**

Your repository contains a `main` branch.

Create a new branch called `feature/localization`, switch to it, commit your changes, push it to GitHub and then merge it into `main` locally.

Finally, delete the local feature branch.

**Q44. Git merge conflicts**

Two engineers modify the same line in `controller.cpp`.

Git produces:

```
<<<<<<< HEAD
double max_speed = 1.0;
=======
double max_speed = 2.0;
>>>>>>> feature/navigation
```

Explain:

a. What happened?
Git tried to combine changes from two branches that both edited the same line in controller.cpp with different values

b. What does `HEAD` represent here?
HEAD points to the tip of your current active branch (the target branch you are merging into, such as main),
c. How do you resolve the conflict if the correct value is `1.5`?

d. What commands complete the merge?
```git add controller.cpp```
```git comit```
e. How can you abort the merge before completing it?

**Q45. Git reset and revert**

Consider the following commit history:

Explain what happens to the commit history, staging area and working directory when executing each command independently:

```
git reset --soft HEAD~1
git reset --mixed HEAD~1
git reset --hard HEAD~1
git revert HEAD
```

Which approach is preferable when commit D has already been pushed to a shared branch? Why?
git reset --soft HEAD~1 deletes the commit and all your files from the hard drive, --mixed keeps staged files but deletes the working folder, --hard only unstages things, and git revert HEAD rewrites history by force-deleting old commits.

**Q46. Git stash**

You are working on `feature/slam`. Your changes are incomplete and include untracked files.

Your team leader asks you to immediately fix a bug on `main`.

Write a Git workflow that temporarily saves your current work, switches branches, fixes and commits the bug, returns to your original branch and restores your unfinished work.

git stash push -u -m "WIP slam feature"
git switch main
git add .
git commit -m "Fix urgent bug on main"
git switch feature/slam
git stash pop

Explain the difference between:

```
git stash apply
git stash pop
```
The first saves tracked changes and includes untracked files. unlike the other which 
**Q47. Git merge vs rebase**

Consider the following commit history:

Draw the resulting commit history for each scenario independently, starting from the diagram above.

Scenario A:

```
git switch main
git merge feature
```

Scenario B:

```
git switch feature
git rebase main
```

Explain which approach rewrites commit history and why rebasing a shared branch can cause problems.

**Q48. GitHub authentication and permissions**

You attempt to push to a company repository:

```
git push origin feature/navigation
```

You receive:

```
remote: Permission to company/robotics.git
denied to developer.

fatal: unable to access repository:
The requested URL returned error: 403
```

Answer the following:

a. What are the possible causes of this error?
no write access on company/robotics.git, wrong remote url, or bad/old token (sometimes looks like a 404).
b. What is the difference between authentication and authorization?
authentication is loging in with your identity, authorization is having permision to push.
c. How can you verify the configured remote URL?
git remote -v shows the url.
d. Can you use your GitHub account password to authenticate Git operations over HTTPS?
no, github doesnt take account paswords over https anymore.
e. How would you configure authentication using a personal access token or SSH?
use a token when pushing over https, or make an ssh key (ssh-keygen -t ed25519), put the public key on github, and switch remote to git@github.com:company/robotics.git.
f. Does successful authentication automatically give you write access to the repository?
no, logging in dosnt mean you can push.
g. Would executing `sudo git push` solve this problem? Explain.
no, root on your pc dosnt give you github permisions and can mess up ssh/file owners.
**Q49. Recovering lost commits**

You accidentally execute:

```
git reset --hard HEAD~3
```

You discover that the three removed commits contained important work.

Assuming the commits are still available locally:

a. How can you find their commit hashes?
run git reflog to see where HEAD pointed before git reset --hard HEAD~3 and grab the commit hash you want back.
b. How can you recover them?
git reset --hard <commit-hash> (or git checkout -b recover <commit-hash>) to move back to that commit.
c. Can Git also recover uncommitted changes discarded by `git reset --hard`?

d. What is the difference between `git log` and `git reflog`?
d. git log vs git reflog: git log shows normal commit history on your branch, while git reflog tracks local HEAD moves even after resets.
**Q50. Final troubleshooting challenge**

You join a robotics project and encounter the following problems:

```
$ ls -ld robot_ws
drwx------  root root  robot_ws

$ cd robot_ws
bash: cd: robot_ws: Permission denied
```

Assume you have authorized `sudo` access. After fixing the directory access, you encounter:

```
$ ./scripts/start.sh
bash: ./scripts/start.sh: Permission denied
```

After fixing the script:

```
$ git push origin main
! [rejected] main -> main (non-fast-forward)
error: failed to push some refs
```

After resolving the branch synchronization issue:

```
$ git status
Changes not staged for commit:
    modified: config/params.yaml

Untracked files:
    build/
    install/
    log/
```

Your objectives:

1. Fix the project ownership and permissions without using `chmod 777`.
2. Make the startup script executable.
3. Synchronize your local Git branch with the remote without losing existing work.
4. Prevent `build/`, `install/` and `log/` from being tracked.
5. Commit only the intended configuration and repository-management changes.
6. Successfully push your changes, assuming you have the required remote authorization.
7. Explain why using `sudo` for every command or force-pushing to `main` is considered bad practice.

Provide the complete sequence of commands and explain your decisions.
