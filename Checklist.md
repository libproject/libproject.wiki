[LPROJ-8](http://mk.myjetbrains.com/youtrack/issue/LPROJ-8): Implement new c++ files addition to project
***
[x] adding "Add New" menu to _plugin_ menu.  
[x] connecting it with ProjectExplorer system.  
[x] dealing with source code of new file wizard, I need to find out: what plugin is it, what systems it have, etc...  
[x] connecting it with OwnManager and ProjectExplorer systems.   
  
  

[LPROJ-9](http://mk.myjetbrains.com/youtrack/issue/LPROJ-9): Make libproject opening only *.libproject files
***
[x] Creating xml-file which defines new mime type. (it mustn't be merely MIME-type of JSON format)  
[x] Implementing some code for registering new mime type when plugin launching up.  
[x] Workaround with ".libproject"-suffix.  
[x] Implementing support for opening .libproj-files from "Open File or Project..." dialog.  
  
  
[LPROJ-10](http://mk.myjetbrains.com/youtrack/issue/LPROJ-10): libproject should be available in master Create Project
***
[x] Implementing basic wizard without generating files.  
[x] Creating a template which must be used by wizard. Wizard should instantiate that template and write in lproj(json) format to project file data that describes what files are related to project.  
+(x) From template instantiates only project file.  
+(x) Template assumes project file and source file.  

[Nota bene](http://doc-snapshot.qt-project.org/qtcreator-extending/qtcreator-dev-wizards.html)  
  
  
[LPROJ-13](http://mk.myjetbrains.com/youtrack/issue/LPROJ-13): Move all json relative code to separate library
***
[x] Rewriting interface code for matching OO-paradigm of "interface": abstract interface and realization.  
[x] Implementing Factory pattern for contolling creation project instances.  
[x] Implementing Singleton pattern for factory instance.  
[x] Moving code of libroject-API to shared library (.so).  
  
  
[LPROJ-14](http://mk.myjetbrains.com/youtrack/issue/LPROJ-14): Add tests to libproject library
***
[x] Creating GoogleTest instance for API and writing tests to it.  
[x] Implementing Makefile target via QMake called "coverage" for code coverage reports. Reports must be generated on user demand by gcov + gcovr bunlde in html format.  
  
  
[LPROJ-12](http://mk.myjetbrains.com/youtrack/issue/LPROJ-12): Subprojects should be implemented
***
[]  
[]  
[]  
