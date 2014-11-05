### Compiler

* (feature) better error-messages
* (bug) ```int [length] = a;``` isn't detected (hanged programm)
* (bug) ``` while( a < lenght)``` incorrect var isn't found
* (bug) doesn't check if printf argmuments present (```printf("asfd", 10, , 30```);

### Interpreter

* (feature) detecting overflow, index out of bounds
* (bug) Out of bounds exception ```a[i] < a[+1]```

### GUI

* (unknow?): Beim Einlesen Fehler nach Programmcutn nochmal staten beenden, sodass Textfeld wieder bearbeitbar.
* (feature) better detection of run/break/error/edit (big icon)
* (feature) tooltips for puttons (run/break,...)
* (feature) hotkey for start
* (feature) save function during run
* (feature) C-Compact specific syntax highlighting

#### Debugger

* (bug) it is possible to go into a library-function (not know how->during run on break)
* (feature) stopping at the end of the programm
* (bug) only jump over for lib-functions (not logical)
* (feature) initialize variables during start
* (feature) doesn't close variable window during function call
* (bug) ```#include<"asdf.cmm">``` doesn't work (space required)

#### Input/Output

* (bug) space at the end of the input necessary
* (bug) crash if nothing is found in the input field (Interpreter:409/Interpreter:490)

### Librarie

* (bug) reading long numbers with scanf()
  * (bug) number isn't recognised
  * (feature) int-overflow -> interpreter
  * (feature) multible spaces
* (feature) hide constants of librarys