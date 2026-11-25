# Linux file permissions cheat sheet

Day 1 of my learning log. File permissions come up in IT support (a user "can't open a file") and in security (files that are too open). The chmod and stat commands below were tested in a scratch folder (chown and id are from the manual pages).

## Reading `ls -l`
```
-rw-r--r-- 1 user group 0 Nov 25 report.txt
```
- First character: `-` file, `d` directory
- Next 9 characters: three groups of `rwx` for **owner**, **group**, **others**
- `r` read, `w` write, `x` run (or enter, for a directory)

So `rw-r--r--` means: owner can read and write, group can read, others can read.

## Numbers
Add them up per group: read = 4, write = 2, execute = 1.

| Number | Meaning |
|---|---|
| 7 | rwx |
| 6 | rw- |
| 5 | r-x |
| 4 | r-- |
| 0 | --- |

Common modes:
- `644` rw-r--r-- normal file
- `600` rw------- private file (like an SSH key)
- `755` rwxr-xr-x program or folder others can use
- `777` everyone can do everything. Almost never right.

## Changing permissions
```
chmod 640 report.txt     # owner rw, group r, others nothing
chmod u+x run.sh         # give the owner execute
chmod g+w report.txt     # give the group write
chmod 755 run.sh
stat -c '%a %n' run.sh   # show the number form
```
Changing owner (needs sudo): `sudo chown alice:staff report.txt`

## Troubleshooting checklist ("Permission denied")
1. `ls -l` the file. Who owns it, what are the bits?
2. `id` to see my user and groups.
3. Do I need `x` on every folder in the path? (A folder needs `x` to be entered.)
4. Fix with the smallest change, for example add the user to the group, rather than `chmod 777`.

## What I learned
- The number form is just adding 4, 2 and 1.
- `777` is a red flag in a security review.
- A script needs the `x` bit before `./run.sh` works.

## How I'd explain it in an interview
"Each file has three permission sets: owner, group and others. If someone gets Permission denied I check the owner and group with `ls -l` and `id`, then give the least access that fixes it."

## Not covered yet
setuid/setgid, sticky bit, ACLs.
