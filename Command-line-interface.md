Get resources from server:
```zsh
$ qres get 123
$ qres get 1,2,3
$ seq 3 | qres get  # Read ids from stdin
```
Create resources on server:
```zsh
$ qres new ~/my/file.txt
$ ls *.txt | qres new  # Create from stdin
```
Edit resources on server:
```zsh
$ seq 3 | qres get | qres mod -f title,description --editor  # Edit fields in Vim
$ seq 3 | qres get | qres mod -f title,description -c 'mycmd -x'  # Modify using external command
```
Generic command:
```zsh
$ qget res 123
$ qget res 123 | qmod -f title --editor
```