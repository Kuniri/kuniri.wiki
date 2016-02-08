> Command line is the practical and easy way to use kuniri. See below the descriptions:

* -h : It shows all command already available

```
kuniri -h
```

* -v : Shows Kuniri version

```
kuniri -v
```

* -e [file_name_output] : Create one single XML with all code.

```
kuniri -e your_output.xml
```

# Parse a simple file or the entire folder

> See the command below:

```
kuniri path/to/your/source/code -o path/to/kuniri/output -l ruby
```

* First parameter is the source code path or the target folder.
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