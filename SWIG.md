# SWIG
An option to run [SWIG](http://swig.org/) to generate the wrapper files has been implemented for Souffle. This enables a program written in other languages such as Java and Python to read in the Datalog input file through the wrapper files and output the corresponding CSV files. These wrapper files are generated through first generating the C++ file for the Datalog file and then compiling it using SWIG.

## Using SWIG option in Souffle
To run the SWIG command line option in Souffle, run
`./souffle -s[language] [.dl file]`

Currently, the languages supported are Java and Python. The language given must be all lowercase.

## Running Souffle in Other Languages
Once the wrapper files have been generated, to use them in your program, you need to import the SwigInterface. Then you may run your program to generate the CSV files.

### Running it in Java

### Running it in Python
