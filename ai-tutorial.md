# Beginner Tutorial
This tutorial guides you through the process of implementing and distributing AI. The resulting AI behaves in a very simple manner. It is capable of moving around and to pass the ball as soon as the AI is in possession of the ball.
<br><br>
[1. Requirements and Prior Knowledge](#1-requirements-and-prior-knowledge)<br>
[2. Development Environment](#2-development-environment)<br>
[3. Implementing the AIBase class](#3-implementing-the-aibase-class)<br>
[4. Information Access](#4-information-access)<br>
[5. Writing AI Logic - Part A](#5-writing-ai-logic-part-a)<br>
[6. Writing AI Logic - Part B](#6-writing-ai-logic-part-b)<br>
[7. AI Distribution](#7-ai-distribution)<br>

## 1. Requirements and Prior Knowledge

It is recommended to understand the basics of the game engine Unity. Being able to use the editor and to understand what game objects and their components ([MonoBehaviours](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)) are, is of benefit. Also, a little knowledge about object oriented programming is of help. This tutorial won't cover any basics regarding Unity and C#.

## 2. Development Environment

In order to get started, you have to download and install [Unity](https://unity3d.com/get-unity/download). This tutorial is based on version2017.1.0f1. Besides Unity, you'll need a C# sharp IDE like Visual Studio or MonoDevelop. The Unity setup is capable of installing one of these IDEs for you. The next step is to clone this git repository or to download <a href="http://civ-git.hochschule-rhein-waal.de/Leckofunny/BRO-Learning-AI/repository/archive.zip?ref=master">the archive</a>. As soon as you open the project inside of Unity, you may open the scene "\BRO-Learning-AI\Assets\BRO Game\MainMenu.unity".  This is the scene where the game itself starts and where you can run your implemented AI.

## 3. Implementing the AIBase class

The very first task is to write a class which derives from [AIBase](api-reference#aibase). Start by creating the directory "\BRO-Learning-AI\Assets\BRO AI\Scripts\MyAI\". Inside of this directory, create the C# script **MyAIBase.cs**. The class which derives from [AIBase](api-reference#aibase) is the origin of the AI to be implemented. It covers meta data and provides references to the logic of the AI. [AIBase](api-reference#aibase) is an abstract class, which requires you to implement the methods GetAIInformation() and AddAIComponents(). This is what your initial AIBase should look like for this tutorial:

```csharp
using BRO.AI;
using UnityEngine;

namespace MyAI
{
    public class MyAIBase : AIBase
    {
        // Member Fields
        private const string m_name = "My AI";
        private const string m_author = "Anonym";
        private const string m_affinity = "Not Applicable";
        private const string m_description = "This is the first time that I write an AI for BRO!!";
        private const AITag m_tag = AITag.Tutorial;
        private const string m_version = "1.0";
        private const string m_date = "December 2016";
        private const string m_pictureFileName = "noImage.jpg";

        public override AIInformation GetAIInformation()
        {
            return new AIInformation(m_name, m_author, m_affinity, m_description, m_tag, m_version, m_date, m_pictureFileName);
        }

        public override void AddAIComponents(GameObject go)
        {
            
        }
    }
}
```

The [AIInformation](api-reference#aiinformation) object stores all the meta data which is displayed during the AI selection within the game.  Being so far, you can now enter the play mode in the Unity editor and check if you can try to add your new AI called "My AI". There is no need to compile the classes yourself. Unity will automatically try to compile your scripts in the background. If there are problems in your source code, Unity will output error logs. Click on "Launch Server", "Host LAN" and then finally on "Add AI". This is what the result should look like:

![Add AI Window](images/tutorial/addAi.png "Add AI Window")

## 4. Information Access

The **Add AI Window** portrays all the information specified within your **MyAIBase** class. If you would proceed now and add the AI to the game, the AI player wouldn't do anything inside the match because there is no actual logic implemented yet. In order to actually make the AI do something, you have to create one or more classes that derive from [AIBehaviour](api-reference#aibehaviour) or [AIEventListner](api-reference#aieventlistener). These classes provide all the relevant information in order to make and execute decisions. Decisions are usually based on the game state and its events such as a ball was thrown, all that information is provided by these classes which you have to inherit from. This class diagram portrays the inheritance:

![AiEventListenerInheritance](/uploads/1a53f22373ff7ef302ecc3dc65d4ac0b/AiEventListenerInheritance.png)

The [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html) class is part of Unity's API. Instances of [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html) can be attached as components to a GameObject. This way the [MonoBehaviours](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html) are used to add the AI logic as components to its controlled GameObject (i.e. player). It also provides all the functionalities of the [component's lifecycle](https://docs.unity3d.com/Manual/ExecutionOrder.html). The [AIBehaviour](api-reference#aibehaviour), which derives from [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html), provides the player's actions and information. Move(Vector3), Blink(Vector3) and PassBall(int) are the available actions to be executed, which only need that method call. The player's information are accessed by the property MyPlayer, so is the MyId (i.e. ID of the player). The [AIEventListner](api-reference#aieventlistener), deriving from [AIBehaviour](api-reference#aibehaviour), adds event functions, which can be overridden by created sub-classes.  All in all, if you don't need events for one of your AI components, you can just simply inherit from [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html) or [AIBehaviour](api-reference#aibehaviour), otherwise derive from [AIEventListner](api-reference#aieventlistener) to get the full stack.

The information of the overall game state is accessed using the static class [GameState](api-reference#game-state), which is available in the namespace **BRO.AI.Framework**:

![gameState](/uploads/cf507dbd17e7404fa5978f73d63810e2/gameState.png)

All information are updated by the end of each frame. Further details can be retrieved from the [API Reference](api-reference).

## 5. Writing AI Logic - Part A

Lets start by creating the class **MyAILogic.cs**. It shall derive from the [AIEventListner](api-reference#aieventlistener) and override the [BallCaughtEvent](api-reference#ballcaughtevent) method. You can create as many Logic classes as you want, but in order to get notified on events it is necessary to derive from the AIEventListener class.

```csharp
using BRO.AI.Framework.Events;

namespace MyAI
{
    public class MyAILogic : AIEventListener
    {
        public override void OnEvent(BallCaughtEvent e)
        {
            
        }
    }
}
```

The goal now is that we are going to pass the ball to a random foe as soon as we get it. The [BallCaughtEvent](api-reference#ballcaughtevent) is triggered whenever a ball was caught by a player, so it could be the AI's player or someone else. Using the MyPlayer property, we can check if we are in possession of the ball now:

```csharp
public override void OnEvent(BallCaughtEvent e)
{
    if (MyPlayer.HasBall)
    {
        PassBall(GameState.GetRemainingEnemies(MyId)[Random.Range(0, GameState.GetRemainingEnemies(MyId).Count)].Id);
    }
}
```

In order to try out this behaviour, you have to reference the created **MyAILogic** script inside the AddAIComponents&lt;T&gt;() function of your **MyAIBase** class:

```csharp
public override void AddAIComponents(GameObject go)
{
    go.AddComponent<MyAILogic>();
}
```

[AddComponent](https://docs.unity3d.com/ScriptReference/GameObject.AddComponent.html) is a function provided by a GameObject of the UnityEngine namespace. It is capable of adding components to a GameObject. Since [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html) is one of the super classes of [AIEventListner](api-reference#aieventlistener),  AddComponent&lt;T&gt;() can also add the recently created **MyAILogic** class. After referencing the class, try out the behaviour inside the play mode (feel free to add multiple AIs). The result is that the AI Players are standing on their initial spots and as soon as they catch the ball, they'll pass it to someone else randomly.

## 6. Writing AI Logic - Part B

This part is about getting the AI player to move. The movement should be executed if the AI player is not in possession of the ball. Frequent Move() calls are required for this behaviour, so first we need to add a function, which is  executed frequently. For this concern, we can make use of the features of Unity. We could use the Update() function, which is called every frame already. Or we can go ahead and invoke a custom function repeatedly. The first thing you have to do is to define the function AIEngineUpdate():

```csharp
void AIEngineUpdate()
{
        
}
```

Then we need to listen to the [MatchStartEvent](api-reference#matchstartevent) and to use MonoBehaviour's [InvokeRepeating](https://docs.unity3d.com/ScriptReference/MonoBehaviour.InvokeRepeating.html) function:

```csharp
public override void OnEvent(MatchStartEvent ev)
{
    InvokeRepeating("AIEngineUpdate", 0, 0.5f);
}
```

[InvokeRepeating](https://docs.unity3d.com/ScriptReference/MonoBehaviour.InvokeRepeating.html) will trigger the AIEngineUpdate() function every 0.5 seconds as soon as the [MatchStartEvent](api-reference#matchstartevent) is received. In order to make the AI player move, while it's not in possession of the ball, we can simply just call the Move() function using a random destination:

```csharp
void AIEngineUpdate()
{
    if (!MyPlayer.HasBall)
    {
        Move(new Vector3(Random.Range(-40, 40), 0, Random.Range(-40, 40)));
    }
 }
```

To prevent bugs, the invocation of the AIEngineUpdate() has to be cancelled. This can be done with the help of the function **OnDestroy**, which is part of the lifecycle of a Monobehaviour.

```csharp
void OnDestroy()
{
    CancelInvoke();
}
```

Running this AI logic results in a behaviour of the bot, which makes the bot move around randomly while changing the target destination every 0.5 seconds. Upon ball retrieval, the movement stops in order to pass the ball. The Tutorial AI, which can be found within the project files (/Assets/BRO AI/Scripts/TutorialAI), is a little more complex and provides a few more details. Make sure to check that out. This is the final **MyAILogic** class:

```csharp
using BRO.AI.Framework;
using BRO.AI.Framework.Events;
using UnityEngine;

namespace MyAI
{
    public class MyAILogic : AIEventListener
    {
        void AIEngineUpdate()
        {
            if (!MyPlayer.HasBall)
            {
                Move(new Vector3(Random.Range(-40, 40), 0, Random.Range(-40, 40)));
            }
        }

        public override void OnEvent(MatchStartEvent ev)
        {
            InvokeRepeating("AIEngineUpdate", 0, 0.5f);
        }

        void OnDestroy()
        {
            CancelInvoke();
        }

        public override void OnEvent(BallCaughtEvent e)
        {
            if (MyPlayer.HasBall)
            {
                PassBall(GameState.GetRemainingEnemies(MyId)[Random.Range(0, GameState.GetRemainingEnemies(MyId).Count)].Id);
            }
        }
    }
}
```


## 7. AI Distribution

BRO features to load custom AIs on run-time. So any people having the build or the project files of BRO are capable of executing anybody's AI. As soon as you created your [AIBase](api-reference#aibase) class setup along with the components for your AI logic, you can go ahead and make a right-click on the root directory, containing all your classes, and click on "Compile Folder". Right after that, a file dialog pops up, which requires you to specify the target location for saving your AI, which is getting compiled to an assembly (*.dll).

![Compile Folder](images/tutorial/compileFolder.png "Compile Folder")

On run-time, BRO looks for all the AI assemblies inside the folder "\BRO-AI-Research\AILibs\" (within the project files) / "\BRO\AILibs\" (that directory is located in the same directory as the bro.exe). You could also just drop the compiled assembly somewhere inside the "Assets" folder of the unity project. This way you can easily share your AIs with everybody. Just keep in mind that everything, that belongs to your AI, has to be in the same directory or in one of the directory's sub-directories.