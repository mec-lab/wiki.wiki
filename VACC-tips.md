# How to only allocate new machines
Some machines in Bluemoon is 10 years old and slow.
Add `--cores-per-socket 7` or `-B *:7` in your command to avoid all 6-core-per-socket machines.
e.g. 
```
srun -B *:7 --pty bash
```
