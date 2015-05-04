Errors in the user's source code, for example compiler or runtime errors, are caught by try/catch constructions. Then the user gets a detailed description of the error and possible reasons.
However, this error management can not handle errors caused by missing files, permission errors or internal crashes. Therefore, we introduced error numbers that refer to a certain problem. All known internal errors are listed below.

## 1xxx - Description Documents Missing or Corrupted
These problems originate from missing or corrupted files in the folder "error" in the C Compact directory.

### 1001 - Error table is missing
This error occurs when the file "error/table.xml" in the C Comapct directory could not be found or it is unreadable. Consequently, error descriptions for the user's source code won't work.

-> Caused by IOException

### 1002, 1003 - Error table data has been modified
The contents of the file "error/table.xml" have been modified so the data is invalid.

-> Caused by ParserException (1002), SAXException (1003)

### 1011 - Error description style information is missing
This error occurs when the file "error/style.css" in the C Comapct directory could not be found or it is unreadable. This error does not necessarily show up as message, eventually the error document is just shown as plain text.

-> Caused by IOException

### 1012 - Error description style information is invalid
The file "error/stlye.css" is empty or its contents are no style information according to CSS standards.

-> Caused when style information is null

### 1021 - Error description document is missing
In this case, there has been a compiler/interpreter/preprocessor error, which occurs when the user types invalid code into the source code text field and tries to run it. Usually, an error description would show in the right part of C Compact's GUI. However, the document containing this description had not been found. This can have two reasons:
* C Comapct is using a language translation that does not contain this error description
* The error description document(s), located in "error", have been deleted

-> Caused by IOException

## 2xxx - Source Code File Exceptions
These error numbers refer to problems when saving or loading files.

### 2001 - Could not save file
This error may occur in the following cases:
* The directory given for saving the current file does not exist
* The given directory refers to a storage medium that has been removed
* The program does not have the permission to write to the given location (eg when writing to root directory)

### 2011, 2012 - Could not read file
C Compact tried to open a file which does not exist. This error also occurs when the file is not readable.
Meaning of the error code:
* [inactive] 2011: C Compact tired to open the latest file
* 2012: C Compact tried to open a file selected with "File" -> "Open"

### 2013 - Could not read library file
This is a rather formal error number as it is never displayed in an error message directly. When the preprocessor tries to open a file and that file is not readable or the system denies the premission to read that file, this error si displayed as error description in the main GUI oc C Compact.

### 2014 - Could not open default quest code
Some quests have a default code which appears when the user starts the quest. This code is saved in "default.cmm" in the quest directory. If there is a problem with that file, this error occurs. Note that this error does not show up when the file "default.cmm" does not exist.

-> Caused by IOException

## 3xxx - Quest Testing Problems
All errors beginning with 3 (errors in this chapter) originate from problems in quest packages or quests. The errors show up when the user tries to run a quest test. Consequently, errors of the form 3xxx are no bug in C Compact.

### 3001 - Proprocessor Exception

### [inactive] 3002 - IOException in Preprocessor

### 3003 - Unknown Exception in Preprocessor

### 3004 - Compiler Crash

### 3005 - Compiler error

## 9xxx - Hardware and Connection Problems

### 9001 - Could not print
This error occurs when you try to print the source code and there is a problem with the printer. To solve problems:
* Make sure your printer is switched on and it is attached to your computer
* Make sure you have the correct printer drivers installed
* Try if you can print with any other program (eg. a text editor)

-> Caused by PrinterException
