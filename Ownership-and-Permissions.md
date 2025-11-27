File ownership and permissions are critical aspects of system security. As we identified previously, the attacker achieved remote code execution on the server by uploading a malicious web shell. We also determined that the www-data user owned the file, which typically represents the user account associated with the web server process. As such, we should investigate additional activity and files owned by www-data to determine what the attacker may have done with their newfound access.

Attackers often target directories with write permissions to upload malicious files. Common writable directories include:

/tmp: The temporary directory is writable by all users, making it a common choice.
/var/tmp: Another temporary directory commonly with world write permissions.
/dev/shm: The shared memory file system, which is also normally writable by all users.
It's a good idea to run the ls -al command to list files in these directories and investigate any suspicious files or changes. We can also leverage the find command to quickly identify files that match our criteria. For example:

find / -user www-data -type f  2>/dev/null | less

The above command returns and lists all files the www-data user owns, starting from the root directory. We are also directing the output of the command into the less command, which allows us to scroll and paginate the output, as there will likely be many entries. To exit out of the less command, press the Q key.

In the output of the command, we notice several benign entries. However, one that sticks out is reverse.elf listed in the /var/www/html/assets/ directory. By listing out the file in more detail (ls -l /var/www/html/assets/reverse.elf), we can see that the file permissions indicate that this file is executable by all users as characterised by the x bit:


<img width="1807" height="662" alt="Screenshot 2025-11-26 221705" src="https://github.com/user-attachments/assets/0d982fee-61ab-4e21-a3a8-a913ec1504bf" />
