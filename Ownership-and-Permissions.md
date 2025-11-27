File ownership and permissions are critical aspects of system security. As we identified previously, the attacker achieved remote code execution on the server by uploading a malicious web shell. We also determined that the www-data user owned the file, which typically represents the user account associated with the web server process. As such, we should investigate additional activity and files owned by www-data to determine what the attacker may have done with their newfound access.

Attackers often target directories with write permissions to upload malicious files. Common writable directories include:

/tmp: The temporary directory is writable by all users, making it a common choice.
/var/tmp: Another temporary directory commonly with world write permissions.
/dev/shm: The shared memory file system, which is also normally writable by all users.
It's a good idea to run the ls -al command to list files in these directories and investigate any suspicious files or changes. We can also leverage the find command to quickly identify files that match our criteria. For example:

find / -user www-data -type f  2>/dev/null | less

The above command returns and lists all files the www-data user owns, starting from the root directory. We are also directing the output of the command into the less command, which allows us to scroll and paginate the output, as there will likely be many entries. To exit out of the less command, press the Q key.

In the output of the command, we notice several benign entries. However, one that sticks out is reverse.elf listed in the /var/www/html/assets/ directory. By listing out the file in more detail (ls -l /var/www/html/assets/reverse.elf), we can see that the file permissions indicate that this file is executable by all users as characterised by the x bit:

<html>
<body>
<!--StartFragment--><p style="box-sizing: border-box; margin: 0px 0px 1.6rem; padding: 0px; font-size: 16px; line-height: 2.6rem; color: rgb(21, 28, 43); font-family: &quot;Source Sans Pro&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Before we investigate the<span> </span><code style="box-sizing: border-box; margin: 0px 0px 0.2rem; padding: 0.5rem; font-family: SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace !important; background-color: rgb(33, 44, 66); color: rgb(255, 255, 255); display: inline; white-space: normal; font-size: 1.4rem; border-radius: 0.3rem !important;">reverse.elf</code><span> </span>file further, there are several other useful<span> </span><code style="box-sizing: border-box; margin: 0px 0px 0.2rem; padding: 0.5rem; font-family: SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace !important; background-color: rgb(33, 44, 66); color: rgb(255, 255, 255); display: inline; white-space: normal; font-size: 1.4rem; border-radius: 0.3rem !important;">find</code><span> </span>commands that can be used to pull particular files during an investigation:</p>
find / -group GROUPNAME 2>/dev/null | Retrieve a list of files and directories owned by a specific group.
-- | --
find / -perm -o+w 2>/dev/null | Retrieve a list of all world-writable files and directories.
find / -type f -cmin -5 2>/dev/null | Retrieve a list of files created or changed within the last five minutes.

<!--EndFragment-->
</body>
</html>
