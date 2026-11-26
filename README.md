# Linux file permissions

Day 1 of my learning log. Permissions come up all the time - a user "can't open a file", or a file is way too open. I tried the chmod and stat commands in a scratch folder; chown and id are from the man pages.

Reading `ls -l`:
```
-rw-r--r-- 1 user group 0 Nov 25 report.txt
```
First character: `-` file, `d` directory. Then 9 characters in three groups of rwx: owner, group, others. r = read, w = write, x = run (or enter, for a folder).

So `rw-r--r--` is: owner can read and write, everyone else can only read.

The numbers: read is 4, write is 2, execute is 1, add them per group.

- 7 = rwx
- 6 = rw-
- 5 = r-x
- 4 = r--
- 0 = nothing

Ones you see a lot: 644 normal file, 600 private (like an ssh key), 755 a program or folder others can use, 777 everyone can do everything (almost never right).

Changing them:
```
chmod 640 report.txt     # owner rw, group r, others nothing
chmod u+x run.sh         # owner gets execute
chmod g+w report.txt     # group gets write
chmod 755 run.sh
stat -c '%a %n' run.sh   # show the number form
```
Changing the owner needs sudo: `sudo chown alice:staff report.txt`

When someone says "Permission denied":
1. `ls -l` the file - who owns it, what are the bits
2. `id` - which user and groups am I
3. every folder in the path needs `x` (you can't enter a folder without it)
4. fix it with the smallest change. add the user to the group before you ever `chmod 777`

What I learned:
- the numbers are just 4 + 2 + 1 added up
- 777 is a red flag in a security review
- a script won't run with `./run.sh` until it has the x bit

Interview answer I'd give: "every file has three permission sets: owner, group, others. if someone gets permission denied I check the owner and groups with `ls -l` and `id`, then give the least access that fixes it."

Haven't got to yet: setuid/setgid, sticky bit, ACLs.
