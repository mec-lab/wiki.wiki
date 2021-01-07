# How to only allocate new machines
add `--cores-per-socket 7` or `-B *:7` in your command.
e.g. 
```
srun -B *:7 --pty bash
```
