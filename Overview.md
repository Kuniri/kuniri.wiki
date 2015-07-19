# Overview

----

> Thousands of applications have focused on code characteristics and behaviour,
for example, we can easily find softwares for extracting code metrics related
to quality, or weakness, or even for documentation. Unfortunately, many of
those tools are focused on some set of languages, it means that, you have to
put so a lot of effort on your new feature. This kind of difficulty, discourage
the work on new features.

> Kuniri aims to be a generic parser for extract code information of many
different languages, and converge it to a standardized output. Moreover, this
parser was designed to be easy and intuitive to add new languages underneath of
Kuniri (at least, it was our original desire). One of the main characteristics
of our project, is the parser oriented to the paradigms, instead of focusing
on specific language. Currently the project has a state machine for handling
"procedural", and "oriented object" paradigms. Besides, it is possible to add
another state machine for handling another kind of state machines (for
example, we want to create one parser for handling hardware description
language).

> Since of the beginning of this project, we invested (and still investing)
hours discussing about architecture, and flexibility. Our goal, was finding a
way for making easier to add a snippet of code responsible for handling one
language, avoiding attach this behaviour to Kuniri. See the picture below:

![alt text](https://github.com/rodrigosiqueira/kuniri/wiki/images/overview.png "Overview")

The picture illustrates the main idea of Kuniri, we have different paradigms
and languages which can be fitted in a single point. After combining
everything, it produces a standardized output.

> We believe that many tools can be constructed using Kuniri as a base. For
example, any tool for extract code metrics could use our parser for achieving
many different languages.

