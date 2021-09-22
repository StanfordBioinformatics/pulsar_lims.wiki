### [${0%/*} and ${0##*/}](https://stackoverflow.com/questions/30980062/0-and-0-in-sh)
${string%substring}  # Deletes shortest match of $substring from back of $string.
${string##substring} # Deletes longest match of $substring from front of $string.

   ${0%/*}
Assuming $0 is a file name, it will give you the directory it is located in. It works the same way as the dirname command.

   ${0##*/}
Assuming $0 is a file name, it will give you the file name without the leading path. It works the same way as the basename command.

### pyenv and pipenv
https://gioele.io/pyenv-pipenv#:~:text=More%20precisely%2C%20it%20installs%20packages,environment%2C%20somewhere%20under%20%24PYENV_ROOT%20.

### [How to wait in bash for several subprocesses to finish](https://stackoverflow.com/questions/356100/how-to-wait-in-bash-for-several-subprocesses-to-finish-and-return-exit-code-0/26240420)
```
#### run processes and store pids in array
  for i in $n_procs; do
    ./procs[${i}] &
    pids[${i}]=$!
  done

####wait for all pids
  for pid in ${pids[*]}; do
    wait $pid
  done
```