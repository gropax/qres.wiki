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
## Generic commands
### Get resources using `qget`
Fetch an object using its location URL:
```zsh
$ echo "http://boug.re/resources/1" | qget
```
Can fetch objects of different types, from different locations:
```zsh
$ echo "http://boug.re/resources/1\nhttp://grou.be/tags/2" | qget
```
Can fetch objects from their ids. (Is it really useful, since we indentify them by their URL?)
```zsh
$ qget res 123
$ seq 3 | qget res
$ qget res 123 | qmod -f title --editor
```