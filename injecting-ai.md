# Injecting AI on Run-time

The purpose of this feature is to enable the user to load AIs on the fly at runtime. This allows for a very fast development process and makes it also possible to share AIs with different people easily.
The best way to figure out how this feature is accomplished, is to walk-through the process backwards starting at the matchmaking lobby. 

## Loading AIs

As soon as the **AddAiWindow** is active, its drop down menu gets updated by calling the function **InitAIDropdown()** inside OnEnable(). InitAIDropdown() instantiates an **AILoader** object, which provides a list of objects of type **AIInstance** using the **GetAIInstances()** method. Each AIInstance object contains information of one **AIBase** class paired to an optional avatar image. By clicking the "ADD" button, the selected AIInstance is passed to the matchmaking lobby and registered as player. The **PlayerRegistrationService** stores a tupel made of the AI player's ID and its related AIBase class.

Right on the start of the match, when the player entities are spawned, the **AIController** component (located on the GameObject of the player) requests its AIBase instance from the PlayerRegistrationService. The AIController then triggers the AddAIComponents() function of the AIBase in order to add the AI logic components to the GameObject of the controlled player. This diagram shows the whole flow:

![Injecting AI Flow](images/technical/loadingAI.png "Injecting AI Flow")

## AILoader

The majority of the AILoader's work is done by calling **GetAIInstances()**. 

```csharp  
public List<AIInstance> GetAIInstances()
        {
            List<AIInstance> aiInstanceList = new List<AIInstance>();

            // This method will load the dlls in the AILibs folder into memory!
            LoadFolderAssemblysIntoMemory();
            // This method will look through all currently loaded assemblys for our AIs.
            // This includes the loaded dlls from the folder as well as all scripts that are currently loaded by the UnityEditor.
            List<AIAssemblyInfo> allAIS = FindAIAssemblies();

            foreach(AIAssemblyInfo info in allAIS)
            {
                AIInstance aiInstance = new AIInstance();

                //Instantiate the AI class
                AIBase aiBase = CreateAIInstance(info);
                aiInstance.Instance = aiBase;

                aiInstance.AvatarSprite = GetPictureOfAI(aiBase.GetAIInformation().GetPictureFileName());
                
                aiInstanceList.Add(aiInstance);
            }
            return aiInstanceList;
        }
```
It starts by initializing a new list for the AIInstances. It then loads all external assemblies from the AILibs directory into memory by calling the ***LoadFolderAssemblysIntoMemory()*** function.

```csharp
 private void LoadFolderAssemblysIntoMemory()
        {
            // Get a list of all Dlls in the folder
            String[] possibleAiPaths = FileUtilities.GetDllPathsFromDirectory(_pathToLibFolder);
            // Loop through each file and try to load the assembly
            foreach (String possibleAIDllPath in possibleAiPaths)
            {
                try
                {
                    Assembly assembly = Assembly.LoadFile(possibleAIDllPath);
                } catch (BadImageFormatException)
                {
                    Debug.Log("Error while loading dll: " + possibleAIDllPath + " seems not to be a dll");
                } catch (Exception)
                {
                    throw;
                }
            }
        }
```
What this code basically does, is looping through all files in the AILibs directory and checking for their file extensions (.dll). All possible found dll files will then be loaded at runtime with the Assembly.LoadFile() method. It is possible, that the dll files are not valid/corrupt. This will raise an exception that has to be handled accordingly. Once the method Assembly.LoadFile() has finished, the libraries cannot be unloaded from memory(!)(just by quitting the whole executable).

After that, it examines the whole scope (AppDomain.CurrentDomain.GetAssemblies()) looking for classes of type **AIBase**.  While developing AIs in the Unity Editor, Unity will try to compile and load all scripts automatically for you. This means, that you can work on your code and don't have to manually compile the AI to the corresponding folder and load it. Your AI will always be loaded in the classpath of the Unity Editor.

```csharp
        private List<AIAssemblyInfo> FindAIAssemblies()
        {
            List<AIAssemblyInfo> aiAssemblys = new List<AIAssemblyInfo>();
            foreach (Assembly assembly in AppDomain.CurrentDomain.GetAssemblies())
            {
                // Loop through each class
                foreach (Type type in assembly.GetTypes())
                {
                    // We found an AI class that inherits from AIBase
                    if (type.BaseType == typeof(AIBase))
                    {
                        AIAssemblyInfo aiAssInfo = new AIAssemblyInfo();
                        // Name of the class (type) that inherits from AIBaseClass (needed to instantiate it later)
                        aiAssInfo.ClassName = type.FullName;
                        // Name of the assembly where the class was found
                        aiAssInfo.Assembly = assembly;
                        aiAssemblys.Add(aiAssInfo);
                    }
                }
            }
            return aiAssemblys;
        }
```
The method will loop through every loaded assembly. As soon as it finds a class that inherits from AIBase, it initializes an **AIAssemblyInfo** object to keep track of the class name (deriving from AIBase) and the assembly. Using the list of all AIAssemblyInfo objects, the referenced AIBase classes get instantiated and added to the aiInstanceList, which is then returned and can be used further by the game.

More details can be retrieved from the in-code documentation