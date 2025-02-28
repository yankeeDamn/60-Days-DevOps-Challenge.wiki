## **Challenge 1: List all files (including hidden ones) in your home directory and sort them by modification time.**
```
ls -lat ~
```

* ls: List files. 
* -l: Use long listing format.
* -a: Show hidden files (files starting with .).
* -t: Sort by modification time.


**Note: This command will list all files, including hidden ones, in your home directory, and show them in order of the most recently modified!**

## **Challenge 2: Create a directory named `devops_challenge_Day1`, navigate into it, and create an empty file named `day1.txt`.**
```
mkdir devops_challenge_Day1
cd devops_challenge_Day1
touch day1.txt
```
* mkdir devops_challenge_Day1: Create a new directory.
* cd devops_challenge_Day1: Navigate into the newly created directory.
* touch day1.txt: Create an empty file named `day1.txt`.

**Note: This will create a directory called devops_challenge_Day1 and place an empty file day1.txt inside it.**

## **Challenge 3: Find the total disk usage of the `/var/log` directory in human-readable format.**
```
du -sh /var/log
```
* du: Disk usage.
* -s: Summarize the total disk usage (without listing individual files).
* -h: Human-readable format (e.g., KB, MB, GB).

**Note: This command will show the total disk usage of the /var/log directory in a human-readable format.**

## **Challenge 4: Create a new user called `devops_user` and add them to the sudo group.**
```
sudo useradd devops_user
sudo usermod -aG sudo devops_user
```
* sudo useradd devops_user: Create the user `devops_user`.
* sudo usermod -aG sudo devops_user: Add `devops_user` to the `sudo` group.

**Note: This will create a new user and grant them sudo privileges.**

## **Challenge 5: Create a group called `devops_team` and add `devops_user` to that group.**
```
sudo groupadd devops_team
sudo usermod -aG devops_team devops_user
```
* sudo groupadd devops_team: Create the group `devops_team`.
* sudo usermod -aG devops_team devops_user: Add `devops_user` to `devops_team`.

**Note: This creates the group devops_team and adds the user devops_user to it.**

## **Challenge 6: Change the permissions of `day1.txt` to allow only the owner to read and write, but no permissions for others.**
```
chmod 600 day1.txt
```
* chmod: Change file mode (permissions).
* 600: Only the owner can read and write (no permissions for others).

**Note:  This will modify the file permissions for day1.txt, allowing only the owner to read and write, with no permissions for anyone else**

## **Challenge 7: Find all files in `/etc` that were modified in the last 7 days.**
```
find /etc -type f -mtime -7
```
* find /etc: Search in the `/etc` directory.
* -type f: Look for files (not directories).
* -mtime -7: Modified within the last 7 days.

**Note: This will find and list all files in the /etc directory that were modified in the last 7 days.**

## **Challenge 8: Write a one-liner command to find the most frequently used command in your shell history.**
```
history | awk '{print $2}' | sort | uniq -c | sort -nr | head -n 1
```
* history: Show the shell command history.
* awk '{print $2}': Extract the command (ignoring the line number).
* sort: Sort the commands.
* uniq -c: Count unique occurrences.
* sort -nr: Sort by frequency in descending order.
* head -n 1: Show the most frequent command.
* -nr: Sorts a file with numeric data in reverse order. Combines -n and -r options.

**Note: This will show the most frequently used command in your shell history.**

---
