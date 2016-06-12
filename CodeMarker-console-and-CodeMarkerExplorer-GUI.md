**Why to mark your code?**

Because you need to index your code blocks.

Use console application to generate markers for your sources

**Usage:**



============================

CMARK /P | /L  [/E] [/R] [/O] [/I infoLevel]

/P      Path to be processed. File or folder.

         You can just give the path to be processed.

/L      File contain the list of paths to be processed.

         This option can be specified more then once with different parameters.

/E      File extensions considered to be processesed.

         If not provided, all supported files will be processes

/R      Works with /P parameter.

         If you need to process also subfolders.

/O      Output results into given file. File will be created or overwrited!

/O      Output info. If no infoLevel in provided, level will be 1.



EXAMPLES:



cmark mySourceFile.java

        Process file 'mySourceFile.java'.

cmark mySourcesFolder

        Process all files from folder 'mySourcesFolder'. No recursivity!

cmark mySourcesFolder /R

        Process all files from folder 'mySourcesFolder' with recursivity.

cmark mySourcesFolder /E php,java,cs /R

        Process only files of type php, java and cs from folder 'mySourcesFolder' recursively.

cmark /L inputList.txt /O outputResult.txt

        Process files listed in the input file 'inputList.txt' and save the result into file 'outputResult.txt'.



============================



**Output Example:**

INFO: 10 files collected in 3 miliseconds.

INFO: 10 files processed in 7 miliseconds.

Use GUI application to visualise the generated markers


