интерфейс
http://doc.qt.digia.com/qtcreator-extending/projectexplorer-iprojectmanager.html

поддержка сессий
http://doc.qt.digia.com/qtcreator-extending/projectexplorer-sessionmanager.html

поддерка целей сборки
http://doc.qt.digia.com/qtcreator-extending/projectexplorer-project.html#target

древовидный список файлов проекта
http://doc.qt.digia.com/qtcreator-extending/projectexplorer-node.html

запуск проекта
http://doc.qt.digia.com/qtcreator-extending/projectexplorer-applicationlauncher.html

установки эдитора
http://doc.qt.digia.com/qtcreator-extending/projectexplorer-editorconfiguration.html

массивный неймспейс эдитора
http://doc.qt.digia.com/qtcreator-extending/texteditor.html

немспейс для работы с плагинами
http://doc.qt.digia.com/qtcreator-extending/extensionsystem.html
здесь есть все для контроля, настройки и запуска плагинов.
ExtensionSystem	Implements the plugin loader framework. Provides a base class for plugins and basic mechanisms for plugin interaction like an object pool.

((dont look at this))
Main:
* plugin must open projects with files nested in directories as far as described in json-file.
* json file must know about: either is there a graphical framework or is there a tests or is there a binding to other languages? (btw, it must strictly separate c, c++98, c++11, c++-draft and so on...) So, if json-file describing it hence plugin will behave relating to type and settings of project.
* of course plugin must have support of CMake.
* i think killer feature will be support of NetBeans- Eclipse- and MonoDevelop- (as MD support c++) projects.

Additional:
* 
((/dont look at this))