# Compiling AI

This feature is used to compile an existing AI to a shareable file. After compilation, the resulting dll can be shared and loaded by other users of the BRO game.

C# files within a directory and its sub-directories can be compiled to an assembly (i.e. dll). This is done by using the editor extension **TinyCompilerMenuItem**. Deriving from the EditorWindow, the TinyCompilerMenuItem class adds a menu item to the  Assets menu. Right-clicking a directory provides the item "Compile Folder":

![Compile Folder](images/tutorial/compileFolder.png "Compile Folder")

Clicking on that function opens a save file dialog for choosing the destination for the new assembly. After that, all the source files get compiled. This is achieved by using the objects of the namespaces System.CodeDom.Compiler and Microsoft.CSharp. Further details can be found inside the official documentation of [microsoft](https://msdn.microsoft.com/en-us/library/saf5ce06(v=vs.110).aspx).  The class provides lots of <a href="http://civ-git.hochschule-rhein-waal.de/Leckofunny/BRO-Learning-AI/blob/master/Assets/BRO%20AI/Scripts/AIFramework/Compiler/Editor/TinyCompilerMenuItem.cs">comments and in-code documentation</a> as well.