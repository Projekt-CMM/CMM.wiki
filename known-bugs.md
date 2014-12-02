### Compiler

* (feature) ~~better error-messages~~
* (fixed) ~~(bug) ```int [length] = a;``` isn't detected (program crashed)~~
* (fixed) ~~(bug) ``` while( a < length)``` incorrect var isn't found~~
* (fixed) ~~(bug) doesn't check if printf argmuments present (```printf("asfd", 10, , 30```);~~

### Interpreter

* (fixed) ~~(feature) detecting overflow, index out of bounds~~
* (fixed) ~~(bug) out of bounds exception ```a[i] < a[+1]```~~

### GUI

* (fixed) ~~(bug) after error at input, file has to be compiled and stopped again so that text fields are editable again~~
* (fixed) ~~(feature) better detection of run/break/error/edit (big icon)~~
* (fixed) ~~(feature) tooltips for buttons (run/break,...)~~
* (feature) hotkey for start
* (feature) ~~save function during run~~
* (feature) ~~C-Compact specific syntax highlighting~~
* (feature) ~~faster debugger steps (1/10 seconds or more)~~

#### Debugger

* (fixed) ~~(bug) it is possible to go into a library-function (by pausing while jumping over library function)~~
* (feature) still showing variables at the end of the programm 
* (fixed) ~~(bug) only jump over for lib-functions (not logical)~~
* (fixed) ~~(feature) initialize variables during start~~
* (feature) don't collapse variable tree table during function call
* (bug) ~~```#include<asdf.cmm>``` doesn't work (space required)~~

#### Input/Output

* (fixed) ~~(bug) space at the end of the input necessary~~
* (fixed) ~~(bug) crash if nothing is found in the input field (Interpreter:409/Interpreter:490)~~

### Library

* (fixed) ~~(bug) reading long numbers with scanf()~~
  * (bug) ~~number isn't recognised~~
  * (fixed) ~~(feature) int-overflow -> interpreter~~
  * (feature) multible spaces
* (fixed) ~~(feature) hide constants of librarys~~