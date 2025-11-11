# Log-Hunt

Author: Yahaya Meddy


Difficulty: Easy

Description:
Our server seems to be leaking pieces of a secret flag in its logs. The parts are scattered and sometimes repeated. Can you reconstruct the original flag?



Summary

I approached this challenge by examining the provided server.log file to locate any repeating or unusual patterns that could indicate parts of the flag. When I first opened the log, it looked like a regular system log with messages such as “INFO User logged in,” “ERROR Connection lost,” and “WARN Disk space low.” There were hundreds of lines to scroll through, so I knew I needed a more efficient way to search for anything that stood out.

After scrolling for a bit, I noticed several lines labeled FLAGPART: followed by what looked like fragments of text that could belong to the flag. This immediately caught my attention, since most CTF flags are split this way across logs or files.

To quickly extract all those pieces without manually searching, I used the grep command:

------------------------------------------------------------------------------------------

```

grep FLAGPART server.log


```
------------------------------------------------------------------------------------------


Running this command displayed all the lines in the log that contained FLAGPART:.
As shown in the screenshot, each result had a different portion of the flag.

<img width="639" height="394" alt="Screenshot 2025-11-11 at 12 55 06 AM" src="https://github.com/user-attachments/assets/28fd7cc1-42d3-4bd1-8542-3a6eaaf23412" />



From there, I combined all the flag fragments in the correct order. By matching the text patterns and aligning the partial words, I was able to reconstruct the complete flag:

------------------------------------------------------------------------------------------


```
picoCTF{us3_y0urlinux_sk1lls_cedfa5fb}

```


------------------------------------------------------------------------------------------
