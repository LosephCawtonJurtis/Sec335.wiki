## Summary
John the Ripper is a command line tool that can be used to attempt to find password hashes

***

### `unshadow`
fed a `passwd` file and a `shadow` file to produce an input for John the Ripper

_syntax_ `sudo unshadow passwd shadow > mypasswd` 

In the above example `sudo` is used because for some reason kali just didn't like it when I tried to use `john` or `shadow` with out `sudo`. Additionally you will want to duplicate `passwd` and `shadow` and then rename the duplicates and use those as your inputs for `unshadow` in the event that something goes wrong.

***

### `john`
will attempt to get the passwords for you, entering just the command `john` will give you examples and the commands.

_syntax_ `sudo john mypasswd`

as that completes you'll open another terminal and after a few moments enter:

_syntax_ `sudo john --show mypasswd`

if anything has been cracked you will see it now