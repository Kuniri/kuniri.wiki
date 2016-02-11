> Command line is the practical and easy way to use kuniri. See below the descriptions:

* -h : It shows all available command: 

```
kuniri -h
```

* -v : Shows Kuniri version

```
kuniri -v
```

* -e [file_name_output] : Indicates a file configuration for kuniri read

```
kuniri -e your_output.xml
```

# Parse a simple file or the entire folder

> See the command below:

```sh
kuniri path/to/your/source/code -o path/to/kuniri/output -l ruby
```

* First parameter is the source code path or target folder.
* ***-o***: means ***"output"***, in other worlds, place output in the specified path.
* ***-l***: indicate which kind of language your project is.

# Summary

| Flags     | Description    |
| ------------- |:-------------:|
| ```-o``` | Output |
| ```-l``` | Laguage type |
| ```-e``` | Configuration file |
| ```-h``` | Help |
| ```-v``` | Version |