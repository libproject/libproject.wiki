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
[ ] Implementing basic wizard without generating files.  
[ ] Creating a template which must be used by wizard. Wizard should instantiate that template and write in lproj(json) format to project file data that describes what files are related to project.  
====( ) From template instantiates only project file.  
====( ) Template assumes project file and two source files: header and source.  
[ ] I don't know yet what will be needed too. :)
[Nota bene](http://doc-snapshot.qt-project.org/qtcreator-extending/qtcreator-dev-wizards.html)