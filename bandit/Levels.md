# Levels and Solutions

## Level 0

```bash
ssh bandit0@bandit.labs.overthewire.org -p2220
```

then enter password bandit0.

## Level 0 --> Level 1

After login from Level 0, there is file readme:
Password in readme: 6y2kwnwK6grgvwvpvLaa2T1cpFEKOhNR
Use this password and ssh as user bandit1

# Level 1 --> Level 2

File that contains next password is called "-", and `cat -` does not work, because it would expect an argument after `-`.
Use `cat < -` instead.
Password is PK8fYLZg2hnHSz83plBL1iEPKdD3QToB

## Level 2 --> Level 3

`cat -- --spaces\ in\ this\ filename--`
7ZZ2LFrykP2zEyvBl4m3clcL7tGYJPME

## Level 3 --> Level 4

xzTXq1rDJQVVAzdv5cHq1TQytTWufAMq

## Level 4 --> Level 5

Correct password is in inhere/-file07

6C7h9GD8M6ai5nr7wo1RonrzFjj9yIrG

## Level 5 --> Level 6

```bash
find -size 1033c
```

yields maybehere07/.file2, which contains
pXa26xhMWaC2SvDotA4r9EgZkulOeSBW

## Level 6 --> Level 7

`find / -group bandit6 -usere bandit7 -size 33c 2>/dev/null`

The `2>/dev/null` redirects all the `permission denied` errors to /dev/null, so you are left with accessible files:
/var/lib/dpkg/info/bandit7.password
Password in there is: Bmnnvf82KzQlfxgAI2d1zYbr1u9pr3E3

## Level 7 --> Level 8

`grep "millionth" data.txt`
VR1ljMayciFxbnUokuQmJFw6QC9VKtub

## Level 8 --> Level 9

You need to first sort, otherwise uniq does not count dupes. uniq only counts repeated consecutive lines.
`sort data.txt | uniq -u`
EjmOSvuAu7sGAHqHVcBDPirRe9T03kxl

## Level 9 --> Level 10

`strings data.txt | grep "=="`
}7;========== the
========== password
========== is
========== B0s2khmbT9u0geKuOoVGW3JZKhndE3BG

## Level 10 --> Level 11

`base64 -d data.txt`
The password is pYfOY6HwUsDj5rL9UvyhU7MCmv8vN5Ro

## Level 11 --> Level 12

`tr < data.txt 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz' 'NOPQRSTUVWXYZABCDEFGHIJKLMnopqrstuvwxyzabcdefghijklm'`
The password is GROozWPO8QyN0mGrjUkID0WCYkZiQxrN

## Level 12 --> Level 13

`xxd -r data.txt`--> This gives you the reverse hexdump.
`file` command tells you what the file is.
From there on, use the required gunzip/bunzip2/tar -xf commands to uncompress on and on until the file is an ASCII text file.
The password is qQYQiHOBPR8zR61qxYqX45quvihF2uzk

## Level 13 --> Level 14

First copy the sshkey.private:
`scp -P 2220 bandit13@bandit.labs.overthewire.org:sshkey.private .`

Then, you must change the file permissions, otherwise you see this warning:

`@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@         WARNING: UNPROTECTED PRIVATE KEY FILE!          @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
Permissions 0640 for 'sshkey.private' are too open.
It is required that your private key files are NOT accessible by others.
This private key will be ignored.
Load key "sshkey.private": bad permissions
`
Change permissions:
`chmod 600 sshkey.private`

Now you can use it as identity file to ssh into Level 14:
`ssh -i sshkey.private bandit14@bandit.labs.overthewire.org -p2220`

The password of Level 14 is aaWecNkG4FhxJQxz07uiwzVP6bJiYS65 and it is at /etc/bandit_pass/bandit14
It is needed for Level 15.

## Level 14 --> Level 15
