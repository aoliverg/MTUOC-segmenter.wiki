## Introduction

This set of scripts and programs segments text files using a SRX (Segmentation Rules eXchange) file. MTUOC-segmenter is offered in several different versions:

* To segment a single file or all the files in a given directory.
* To use in the terminal or with a Graphical User Interface (GUI).

The combination of these two conditions gives 4 versions of the program:

* MTUOC-segmenter.py: segments a single file using the terminal.
* MTUOC-segmenterGUI: segments a single file using the Graphical User Interface (GUI).
* MTUOC-segmenterDIR.py: segments all files in a directory using the terminal.
* MTUOC-segmenterDIRGUI.py: segments all files in a directory using the Graphical User Interface (GUI).

**Prerequisites**

The prerequisites are given in the requirements.txt file. To install them use:

```pip install install -r requirements.txt```

or ```pip3``` depending on your installation.

## MTUOC-segment.py

This program segments a single file using the terminal. You can use the option -h to get the help of the program:

```
python3 MTUOC-segmenter.py -h
usage: MTUOC-segmenter.py [-h] -i INPUT_FILE -o OUTPUT_FILE -s SRXFILE -l SRXLANG [-p]

A script to segment a text file.

optional arguments:
  -h, --help            show this help message and exit
  -i INPUT_FILE, --input_file INPUT_FILE
                        The input file to segment.
  -o OUTPUT_FILE, --output_file OUTPUT_FILE
                        The output segmented file.
  -s SRXFILE, --srxfile SRXFILE
                        The SRX file to use
  -l SRXLANG, --srxlang SRXLANG
                        The language as stated in the SRX file
  -p, --paramark        Add the <p> paragraph mark (useful for Hunalign).
```

To segment the file named file.txt into the file file-seg.txt using the SRX file segment.srx for the language Spanish, you can write:

```python3 MTUOC-segmenter.py -i file.txt -o file-seg.txt -s segment.srx -l Spanish```

The file file-seg.txt will contain the segmented text.

If you indicate a language not present in the SRX file, an error message and the list of availabre languages in the SRX will be shown:

```
python3 MTUOC-segmenter.py -i file.txt -o file-seg.txt -s segment.srx -l Sorbian
Language  Sorbian  not available in  segment.srx
Available languages: Greek, Polish, English, Romanian, Dutch, Slovak, Icelandic, Russian, Default, ByLineBreak, ByTwoLineBreaks, Slovenian, Catalan, Spanish, German, Danish, Esperanto, French, Ukrainian, Belarusian, Galician, Japanese, Breton, Portuguese, Italian, Tamil, Generic, Persian
```

If you plan to use the segmented files with Hunalign it may be useful to add the <p> mark in all paragraphs. To do so, use the -p option:

```python3 MTUOC-segmenter.py -i file.txt -o file-seg.txt -s segment.srx -l Spanish -p```



## MTUOC-any2textGUI 

This program converts a single file using the Graphical User Interface (GUI). When starting the program, the following GUI appears:

![](https://github.com/aoliverg/imageswiki/blob/main/MTUOC-any2textGUI.png)

Use the **Select file** button to select the file to convert, and the **Convert!** button to convert it to text. You can activate the **Fix PDF** option for PDF files that produce incorrect line breaks.

## MTUOC-any2textDIR.py

A program to convert all files in a directory using the terminal. You can use the -h option to get the help of the program.

```
python3 MTUOC-any2textDIR.py -h
usage: MTUOC-any2textDIR.py [-h] -i INPUTDIR -o OUTPUTDIR [-f]

MTUOC-any2textDIR: A script to convert several file formats to text using textract. It convert all
the files in one directory and stores the converted files in another directory (if the output
directory does not exists, it will be created). See available file formats and requirements at:
https://textract.readthedocs.io/en/stable/

optional arguments:
  -h, --help            show this help message and exit
  -i INPUTDIR, --input INPUTDIR
                        The input dir containing the files to convert.
  -o OUTPUTDIR, --output OUTPUTDIR
                        The output dir where the converted files will be stored. If it doesn't
                        exist, it will be created
  -f, --fixpdf          Fix some issues in PDF conversion.
```

To convert all the files in the folder inDIR and save the converted files in the outDIR directory (if the directory doesn't exist, it will be created), do:

```python3 MTUOC-any2textDIR.py -i inDIR -o outDIR```

The names of the converted files will be the same of the original files adding .txt.

When converting PDF files, you can use the -f option to try to fix the incorrect line breaks in the document. It uses a simple heuristic so it is advisable to convert without the -f option and check the results, and if incorrect line breaks appear, then use the -f option and check if the conversion is better.

## MTUOC-any2textDIRGUI.py

A program to convert all files in a directory using the Graphical User Interface (GUI). When starting the program, the following GUI appears:

![](https://github.com/aoliverg/imageswiki/blob/main/MTUOC-any2textDIRGUI.png)

Use the **Select input dir.** button to select the input directory containing the files to convert, the **Select output dir.** button to select the directory where the converted files will be stored, and the **Convert!** button to convert all the files to text. You can activate the **Fix PDF** option for PDF files that produce incorrect line breaks.

