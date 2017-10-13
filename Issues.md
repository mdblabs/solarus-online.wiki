### Linking Errors 
[MAC] Quest Editor - Qt and Solarus libraries not found.

`install_name_tool -change @rpath/QtWidgets.framework/Versions/5/QtWidgets /Volumes/Home/Qt/5.8/clang_64/lib/QtWidgets.framework/Versions/5/QtWidgets solarus-quest-editor`

`install_name_tool -change  @rpath/QtGui.framework/Versions/5/QtGui /Volumes/Home/Qt/5.8/clang_64/lib/QtGui.framework/Versions/5/QtGui solarus-quest-editor`

`install_name_tool -change @rpath/QtCore.framework/Versions/5/QtCore /Volumes/Home/Qt/5.8/clang_64/lib/QtCore.framework/Versions/5/QtCore solarus-quest-editor`

`install_name_tool -change @rpath/libsolarus.1.dylib /Volumes/Home/Documents/Proyectos/Videojuegos/Solarus/solarus-online/build/libsolarus.1.dylib solarus-quest-editor`

`install_name_tool -change @rpath/libsolarus-gui.dylib /Volumes/Home/Documents/Proyectos/Videojuegos/Solarus/solarus-online/build/gui/libsolarus-gui.dylib solarus-quest-editor`