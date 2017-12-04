Get resources from server:
```zsh
$ qres get 123
$ qres get 1,2,3
$ seq 3 | qres get  # Read ids from stdin
```
Create resources from server:
```zsh
$ qres new ~/my/file.txt
$ ls *.txt | qres new  # Create from stdin
```