`apt install <command>` : Install commands

`ls` : list files / directories

`vim .bashrc` : edit bash for example add alias

`cp <filename> <path destination>` : copy file to destination, example: cp readme.txt /myMedia

`rm <filename>` : delete file (-rf: recursive and force)

`mv <filename/directory>` : move file o dir

`rsync -av /dir /dir2` : copy a lot files, if files exist it doesn't nothing

`touch -filename` : make a new file  (also you can use `> filename`)

`du -sh /var/lib ` : show space occuped in MB

`stat <filename>` : show information about file

`zip -r <filename> <directory>` : zip directory , e.x. `zip -r backup.zip /images`

`unzip backup.zip` : unzip files 

`zipinfo backup.zip` : show file content

`tree` : show tree directory

`find` : search files and directories | e.x. `find . -mtime +5` `find . -iname 'archivo*'` > I can action when it find files `find . -iname 'archivo*' -delete`

`cal` : show calendar

`date` : date

`bc` : simple calculator

`ps fax` : show process running

`kill <pid>` : kill process

`kill <nameprocess>` : kill group process

`curl <url>` : view url in consola (`curl ifconfig.me`: return my public ip)

`cat readme.txt` : show content file

`grep` : filter content in files

`|` : pip, send the first command output like input to next command

`df -h` : show information about disk and partition

`top` : show procces running and resources used

## Shortcuts

`history` : show history commands, We can use pip & grep

`ctrl + r` : search last command use it (ctrl + r again: show previous commands)

`ctrl + e` : go to end of the line

`ctrl + a` : go to beginning of the line

`ctrl + flecha` : move between words

`tab` : autocomplete 

`bg` : send command to background

`fg` : send commando to front

`exit or Ctrl + d` : exit console
























