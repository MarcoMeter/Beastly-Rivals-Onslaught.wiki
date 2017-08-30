# Welcome to BRO's Wiki!

This wiki documents technical and game design affairs.

# Important note!!

This project has been developed with **Unity version 2017.1.0f3**!

This build of the Unity Engine supports .net 4.6, which is essential for using machine learning libraries such as [numl](http://numl.net/) and [Encog](http://www.heatonresearch.com/encog/).


## AI Framework

BRO offers the opportunity to develop computer controlled players by using the available framework. The AI Framework is used to access the state of the game, to listen to game related events and to execute actions. Besides implementing AI for the purpose of entertainment, the framework provides enough freedom to work on learning AI using various machine learning techniques. 

* [Beginner Tutorial](ai-tutorial)
* [API Reference](api-reference)


## Technical Documentation

This prototype is developed with the game engine Unity 2017.1.0f3. The networking is done with the middleware Photon Bolt.

**AI Framework**

* [Compiling AI](compiling-ai)
* [Injecting AI on Run-time](injecting-ai)
* [Game State Distribution](game-state-distribution)
* [AI Events](ai-events)

**Match Preliminaries**

* [Player Registration](player-registration)

<!-- **Game** -->



## [Game Design Document](game-design-document)  (WIP)

Beastly Rivals Onslaught is a multiplayer online survival arena (MOSA). Up to eight players compete each other during a fast-paced match. The player's ultimate goal is to survive during the whole match. Located on a tight [pitch](pitch), one randomly chosen player gets assigned with a [ball](ball). Given that ball, a [beast](beast) chases that player until it's in range to kill the player in possession of the ball. Over time, the beast gets more accurate and faster. In order to survive, the player has to pass the ball to other players. The last man standing wins the match. Besides moving on the battlefield, each player can make use of one of the special [abilities](abilities). Such an ability is blinking. The player may teleport to any location on the pitch as long as the ability is not on cooldown.

