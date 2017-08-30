# API Reference

This API documentation covers only the essential parts of implementing AI for BRO.
<br><br>
[AIBase](#aibase)

&nbsp;&nbsp;&nbsp;&nbsp;<a href="#aiinformation">AIInformation</a>

[GameState](#game-state)

&nbsp;&nbsp;&nbsp;&nbsp;<a href="#player">Player</a>

&nbsp;&nbsp;&nbsp;&nbsp;<a href="#playerstate">PlayerState</a>

&nbsp;&nbsp;&nbsp;&nbsp;<a href="#matchstate">MatchState</a>

&nbsp;&nbsp;&nbsp;&nbsp;<a href="#beast">Beast</a>

&nbsp;&nbsp;&nbsp;&nbsp;<a href="#beastthreatlevel">BeastThreatLevel</a>

[AIBehaviour](#aibehaviour)

[AIEventListener](#aieventlistener)

&nbsp;&nbsp;&nbsp;&nbsp;<a href="#matchstartevent">MatchStartEvent</a>

&nbsp;&nbsp;&nbsp;&nbsp;<a href="#matchdoneevent">MatchDoneEvent</a>

&nbsp;&nbsp;&nbsp;&nbsp;<a href="#playerkilledevent">PlayerKilledEvent</a>

&nbsp;&nbsp;&nbsp;&nbsp;<a href="#playerblinkedevent">PlayerBlinkedEvent</a>

&nbsp;&nbsp;&nbsp;&nbsp;<a href="#ballpassedevent">BallPassedEvent</a>

&nbsp;&nbsp;&nbsp;&nbsp;<a href="#ballcaughtevent">BallCaughtEvent</a>

[Inheritance: MonoBehaviour > AIBehaviour > AIEventListener](#inheritance-monobehaviour-aibehaviour-aieventlistener)
<br><br><br>

# AIBase
AIBase is an abstract class in the namespace BRO.AI. Every to be implemented AI should start with a class which derives from AIBase. That abstract class requires the implementation of the functions GetAIInformation and AddAIComponent. Having a class of this type is necessary for being found on run-time by the game to actually use the implemented AI. An example for a class deriving from AIBase can be found inside the [tutorial](ai-tutorial#3-implementing-the-aibase-class).

## Public Functions

### public abstract AIInformation GetAIInformation()

Returns an instance of the specified [AI information](api-reference#aiinformation).

### public abstract void AddAIComponents(GameObject go)

Adds MonoBehaviours, AIBehaviours and AIEventListener to the referenced GameObject. Inside the implementation of this function use go.AddComponent&lt;T&gt;() to add your AI logic classes.

```csharp
go.AddComponent<TutorialAI>();
```
In this case TutorialAI is of type AIEventListener. Follow this link to get more information about the function [AddComponent](https://docs.unity3d.com/ScriptReference/GameObject.AddComponent.html).

## AIInformation

An instance of the AIInformation stores the following meta data of the implemented AI, which are required by the constructor:

<table>
  <tr>
    <th><b>Type</b></th>
    <th><b>Field</b></th>
  <tr>
    <td>string</td>
    <td>name</td>
  </tr>
  <tr>
    <td>string</td>
    <td>author</td>
  </tr>
  <tr>
    <td>string</td>
    <td>affinity</td>
  </tr>
  <tr>
    <td>string</td>
    <td>description</td>
  </tr>
  <tr>
    <td>AITag</td>
    <td>tag</td>
  </tr>
  <tr>
    <td>string</td>
    <td>version</td>
  </tr>
  <tr>
    <td>string</td>
    <td>date</td>
  </tr>
  <tr>
    <td>string</td>
    <td>pictureFileName</td>
  </tr>
</table>
<br><br><br>

# Game State

The public class GameState of the namespace BRO.AI.Framework provides public and static member properties for representing the state of the game.

<table>
  <tr>
    <th><b>Type</b></th>
    <th><b>Property</b></th>
    <th><b>Description</b></th>
  <tr>
    <td>List&lt;<a href="#player">Player</a>&gt;</td>
    <td>Players</td>
    <td>Returns a list of all players. Players who already lost are present inside that list.</td>
  </tr>
  <tr>
    <td>List&lt;<a href="#player">Player</a>&gt;</td>
    <td>RemainingPlayers</td>
    <td>Returns a list of all players who are still competing each other.</td>
  </tr>
  <tr>
    <td><a href="#player">Player</a></td>
    <td>BallCarrier</td>
    <td>Returns the player who is in possession of the ball.</td>
  </tr>
  <tr>
    <td><a href="#player">Player</a></td>
    <td>LastPassingPlayer</td>
    <td>Returns the player who passed the ball last.</td>
  </tr>
  <tr>
    <td><a href="#beast">Beast</a></td>
    <td>Beast</td>
    <td>Returns the beast which provides further information about that match entity.</td>
  </tr>
  <tr>
    <td>bool</td>
    <td>IsPowerShot</td>
    <td>Returns true if a power shot is charging.</td>
  </tr>
  <tr>
    <td>float</td>
    <td>PowerShotCharge</td>
    <td>Returns the amount of the power shot charge.</td>
  </tr>
  <tr>
    <td><a href="#matchstate">MatchState</a></td>
    <td>State</td>
    <td>Returns the state of the match itself.</td>
  </tr>
</table>

It provides public functions as well:

<table>
  <tr>
    <th><b>Type</b></th>
    <th><b>Function</b></th>
<th><b>Parameter</b></th>
    <th><b>Description</b></th>
</tr>
  <tr>
    <td>List&lt;<a href="#player">Player</a>&gt;</td>
    <td>GetRemainingEnemies</td>
<td>int excluginPlayerId</td>
    <td>Returns a list of all remaining players excluding the one who is specified as parameter.</td>
  </tr>
</table>

## Player

<table>
  <tr>
    <th><b>Type</b></th>
    <th><b>Property</b></th>
    <th><b>Description</b></th>
  <tr>
    <td>int</td>
    <td>Id</td>
    <td>Returns the player's id.</td>
  </tr>
  <tr>
    <td><a href="#playerstate">PlayerState</a></td>
    <td>State</td>
    <td>Returns the player's state.</td>
  </tr>
  <tr>
    <td>int</td>
    <td>Id</td>
    <td>Returns the player's id.</td>
  </tr>
  <tr>
    <td>int</td>
    <td>Lifes</td>
    <td>Returns the player's remaining lifes.</td>
  </tr>
  <tr>
    <td>int</td>
    <td>Kills</td>
    <td>Returns the player's scored kills. Being humiliated reduces this score.</td>
  </tr>
  <tr>
    <td>bool</td>
    <td>HasBall</td>
    <td>Tells if the player is in possession of the ball.</td>
  </tr>
  <tr>
    <td>bool</td>
    <td>BlinkOnCooldown</td>
    <td>States if the blink ability is on cooldown.</td>
  </tr>
  <tr>
    <td>float</td>
    <td>RemainingBlinkCooldown</td>
    <td>Returns the remaining cooldown of the blink ability.</td>
  </tr>
  <tr>
    <td><a href="https://docs.unity3d.com/ScriptReference/Vector3.html">UnityEngine.Vector3</a></td>
    <td>Position</td>
    <td>Returns the player's position.</td>
  </tr>
  <tr>
    <td><a href="https://docs.unity3d.com/ScriptReference/Quaternion.html">UnityEngine.Quaternion</a></td>
    <td>Rotation</td>
    <td>Returns the player's rotation.</td>
  </tr>
</table>

### PlayerState

<table>
<tr>
<th><b>State</b></th>
<th><b>Description</b></th>
</tr>
<tr>
<td>MatchStartState</td>
<td>This is the phase before the game ultimately commences.</td>
</tr>
<tr>
<td>DeadState</td>
<td>This state is present if the player got killed. This state is final, if the player doesn't have any lifes left.</td>
</tr>
<tr>
<td>ReviveState</td>
<td>Upon on death and if the player has lifes left, the ReviveState brings the player back into the match.</td>
</tr>
<tr>
<td>AliveState</td>
<td>Within this State, the player can carry out all the available actions (i.e. the player plays the match).</td>
</tr>
</table>

## MatchState

<table>
<tr>
<th><b>State</b></th>
<th><b>Description</b></th>
</tr>
<tr>
<td>MatchStartState</td>
<td>This is the phase before the game ultimately commences.</td>
</tr>
<tr>
<td>PlayerDeadState</td>
<td>If one player got killed.</td>
</tr>
<tr>
<td>PlayerReviveState</td>
<td>If one player died and is about to revive.</td>
</tr>
<tr>
<td>PlayerAliveState</td>
<td>This state is running, if all remaining players are running the actual match trying to outplay someone.</td>
</tr>
<tr>
<td>MatchEndState</td>
<td>This state is present as soon as the match concludes.</td>
</tr>
</table>

## Beast

<table>
  <tr>
    <th><b>Type</b></th>
    <th><b>Property</b></th>
    <th><b>Description</b></th>
  <tr>
    <td>float</td>
    <td>Speed</td>
    <td>Returns the beast's speed.</td>
  </tr>
  <tr>
    <td>float</td>
    <td>RotationSpeed</td>
    <td>Returns the beast's rotation speed.</td>
  </tr>
  <tr>
    <td><a href="https://docs.unity3d.com/ScriptReference/Vector3.html">UnityEngine.Vector3</a></td>
    <td>Position</td>
    <td>Returns the beast's position.</td>
  </tr>
  <tr>
    <td><a href="https://docs.unity3d.com/ScriptReference/Quaternion.html">UnityEngine.Quaternion</a></td>
    <td>Rotation</td>
    <td>Returns the beast's rotation.</td>
  </tr>
</table>
<br><br><br>

# AIBehaviour

Using the BRO.AI.Framework namespace, the AIBehaviour is available, which grants access to the controlled player's information and actions.

### Protected Properties

<table>
<tr>
<th><b>Type</b></th>
<th><b>Property</b></th>
<th><b>Description</b></th>
</tr>
<tr>
<td>int</td>
<td>MyId</td>
<td>Id of the controlled player.</td>
</tr>
<tr>
<td><a href="#player">Player</a></td>
<td>MyPlayer</td>
<td>Information of the controlled player.</td>
</tr>
</table>

### Protected Functions

<table>
<tr>
<th><b>Type</b></th>
<th><b>Function</b></th>
<th><b>Parameter</b></th>
<th><b>Description</b></th>
</tr>
<tr>
<td>bool</td>
<td>Move</td>
<td>Destination (<a href="https://docs.unity3d.com/ScriptReference/Vector3.html">UnityEngine.Vector3</a>)
<td>Starts moving the player to the specified destination.</td>
</tr>
<tr>
<td>bool</td>
<td>Blink</td>
<td>Destination (<a href="https://docs.unity3d.com/ScriptReference/Vector3.html">UnityEngine.Vector3</a>)
<td>Teleports the player to the specified destination.</td>
</tr>
<tr>
<td>bool</td>
<td>PassBall</td>
<td>Target (int)
<td>Passes the ball to the mentioned target player using the player's id.</td>
</tr>
<tr>
<td>void</td>
<td>StopMove</td>
<td>
<td>Aborts any movement right away.</td>
</tr>
<tr>
<td>void</td>
<td>Taunt</td>
<td>TauntId (int)
<td>If the player scored a kill, he can play a taunt animation. 1 - 8 are available animation id's to input.</td>
</tr>
</table>

<br><br><br>

# AIEventListener

The AIEventListener is derived from the AIBehaviour. It adds match related events to the designated class which inherits AIEventListener. These are the event functions, which can be overriden in order to listen to them:

```csharp
public override void OnEvent(MatchStartEvent ev) { }

public override void OnEvent(MatchDoneEvent ev) { }

public override void OnEvent(PlayerKilledEvent ev) { }

public override void OnEvent(PlayerBlinkedEvent ev) { }

public override void OnEvent(BallPassedEvent ev) { }

public override void OnEvent(BallCaughtEvent e) { }
```

### MatchStartEvent

This event is triggered as soon as all match related entities are ready to play.

### MatchDoneEvent

This event is triggered as soon as the match concluded.

<table>
<tr>
<th><b>Type</b></th>
<th><b>Property</b></th>
<th><b>Description</b></th>
</tr>
<tr>
<td>int</td>
<td>Winner</td>
<td>Id of the player who won.</td>
</tr>
</table>

### PlayerKilledEvent

This event is triggered as soon as a player got killed by the beast.

<table>
<tr>
<th><b>Type</b></th>
<th><b>Property</b></th>
<th><b>Description</b></th>
</tr>
<tr>
<td>bool</td>
<td>Humilated</td>
<td>A player is humiliated, if he wasn't killed by anyone.</td>
</tr>
<tr>
<td>int</td>
<td>Killer</td>
<td>Id of the player who passed the ball last (i.e. who is responsible for the scored kill).</td>
</tr>
<tr>
<td>int</td>
<td>Victim</td>
<td>Id of the player who died.</td>
</tr>
</table>

### PlayerBlinkedEvent

This event is triggered as soon as a player used his blink ability to teleport to a certain location.

<table>
<tr>
<th><b>Type</b></th>
<th><b>Property</b></th>
<th><b>Description</b></th>
</tr>
<tr>
<td>int</td>
<td>Player</td>
<td>Id of the player who blinked.</td>
</tr>
<tr>
<td><a href="https://docs.unity3d.com/ScriptReference/Vector3.html">UnityEngine.Vector3</a></td>
<td>Destination</td>
<td>Target position for the player's teleportation.</td>
</tr>
</table>

### BallPassedEvent

This event is triggered as soon as a player passed the ball.

<table>
<tr>
<th><b>Type</b></th>
<th><b>Property</b></th>
<th><b>Description</b></th>
</tr>
<tr>
<td>bool</td>
<td>InitialBall</td>
<td>If the ball is initially passed, meaning none of the players passed the ball, InitialBall is true.</td>
</tr>
<tr>
<td>int</td>
<td>Source</td>
<td>Id of the player who passed the ball.</td>
</tr>
<tr>
<td>int</td>
<td>Target</td>
<td>Id of the target player.</td>
</tr>
</table>

### BallCaughtEvent

This event is triggered as soon as a player caught the ball.

<table>
<tr>
<th><b>Type</b></th>
<th><b>Property</b></th>
<th><b>Description</b></th>
</tr>
<tr>
<td>int</td>
<td>Catcher</td>
<td>Id of the player who caught the ball.</td>
</tr>
</table>

<br><br><br>

# Inheritance: MonoBehaviour > AIBehaviour > AIEventListener

The AIBehaviour class (namespace: BRO.AI.Framework) is used as component (due to the inheritance of [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)) to implement logic for the AI. It provides the controlled player's information and actions.  On top of the AIBehaviour, the AIEventListener can be used to listen to match related Events. This diagram portrays the inherited properties and functions:

<img src="images/tutorial/AIEventListenerInheritance.png">