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

If you indicate a language not present in the SRX file, an error message and the list of available languages in the SRX will be shown:

```
python3 MTUOC-segmenter.py -i file.txt -o file-seg.txt -s segment.srx -l Sorbian
Language  Sorbian  not available in  segment.srx
Available languages: Greek, Polish, English, Romanian, Dutch, Slovak, Icelandic, Russian, Default, ByLineBreak, ByTwoLineBreaks, Slovenian, Catalan, Spanish, German, Danish, Esperanto, French, Ukrainian, Belarusian, Galician, Japanese, Breton, Portuguese, Italian, Tamil, Generic, Persian
```

If you plan to use the segmented files with Hunalign it may be useful to add the <p> mark in all paragraphs. To do so, use the -p option:

```python3 MTUOC-segmenter.py -i file.txt -o file-seg.txt -s segment.srx -l Spanish -p```



## MTUOC-segmentGUI 

This program segments a single file using the Graphical User Interface (GUI). When starting the program, the following GUI appears:

![](https://github.com/aoliverg/imageswiki/blob/main/MTUOC-segmenterGUI.png)

Use the **Select input file** button to select the file to segment and the **Select output file** to select the file that will store the segmented text. Then select an SRX file with the button **Select SRX file**. The drop list will then contain the available languages in the selected SRX file. Select the SRX language to use from the list. Mark the check button **Para. <p> mark** if you want to add the <p> paragraph mark. Click the **Segment!** button to segment the file.




## MTUOC-segmentDIR.py

This program segments all the files in a given directory using the terminal. You can use the option -h to get the help of the program:

```
python3 MTUOC-segmenterDIR.py -h
usage: MTUOC-segmenterDIR.py [-h] -i INPUT_DIR -o OUTPUT_DIR -s SRXFILE -l SRXLANG [-p]

A script to segment all the files in one directory and save the segmented files in another
directory.

optional arguments:
  -h, --help            show this help message and exit
  -i INPUT_DIR, --input_dir INPUT_DIR
                        The input dir containing the text files to segment
  -o OUTPUT_DIR, --output_dir OUTPUT_DIR
                        The output dir to save the segmented files. If it doesn't exist, it will be
                        created
  -s SRXFILE, --srxfile SRXFILE
                        The SRX file to use
  -l SRXLANG, --srxlang SRXLANG
                        The language as stated in the SRX file
  -p, --paramark        Add the <p> paragraph mark (useful for Hunalign).
```

To segment all the files in the inDIR directory and store the segmented files in the outDIR directory, using the SRX file segment.srx for the language Spanish, you can write:

```python3 MTUOC-segmenterDIR.py -i inDIR -o outDIR -s segment.srx -l Spanish```

The directory outDIR will contain the all the segmented files.

If you indicate a language not present in the SRX file, an error message and the list of available languages in the SRX will be shown:

```
python3 MTUOC-segmenterDIR.py -i inDIR -o outDIR -s segment.srx -l  Sorbian
Language  Sorbian  not available in  segment.srx
Available languages: Greek, Polish, English, Romanian, Dutch, Slovak, Icelandic, Russian, Default, ByLineBreak, ByTwoLineBreaks, Slovenian, Catalan, Spanish, German, Danish, Esperanto, French, Ukrainian, Belarusian, Galician, Japanese, Breton, Portuguese, Italian, Tamil, Generic, Persian
```

If you plan to use the segmented files with Hunalign it may be useful to add the <p> mark in all paragraphs. To do so, use the -p option:

```python3 MTUOC-segmenterDIR.py -i inDIR -o outDIR -s segment.srx -l Spanish -p```


## MTUOC-segmentDIRGUI 

This program segments all the files in a given directory using the Graphical User Interface (GUI). When starting the program, the following GUI appears:

![](https://github.com/aoliverg/imageswiki/blob/main/MTUOC-segmentDIRGUI.png)

Use the **Select input directory** button to select the directory containing the files to segment and the **Select output directory** to select directory where the segmented files will be stored. Then select an SRX file with the button **Select SRX file**. The drop list will then contain the available languages in the selected SRX file. Select the SRX language to use from the list. Mark the check button **Para. <p> mark** if you want to add the <p> paragraph mark. Click the **Segment!** button to segment the files.
