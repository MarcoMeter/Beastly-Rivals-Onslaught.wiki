# Game State Distribution

The complete game state information is updated by the end of each frame using Unity's **LateUpdate()** function or using a coroutine to wait for the end of the frame. This applies to events as well. The game state is repsented by the classes **GameState**, **Player** and **Beast**. The properties of these classes are described in the [API Reference](api-reference#game-state). This part of the documentation focuses on how these properties are set.

## Updating the GameState

The GameState class is a singleton, which provides public and static member properties to distribute the information. The information itself is set using the **UpdateGameStateInfo** function:

```csharp
public static void UpdateGameStateInfo(List<Player> players, List<Player> remainingPlayers, Player ballCarrier, Player lastPassingPlayer, Beast beast, int matchState)
{
        // Apply information
        m_players = players;
        m_remainingPlayers = remainingPlayers;
        m_ballCarrier = ballCarrier;
        m_lastPassingPlayer = lastPassingPlayer;
        m_beast = beast;
        m_state = (MatchState)matchState;
}
```

The **GameStateDistributionService** (component of the GameController) is in charge of calling that function and to provide the information. The **GameController** possesses and manipulates most of the match's internal information. This way it easily gathers the information and wraps them in Player and Beast classes.

## Updating MyPlayer

**MyPlayer** is a member property of the [AIBehaviour](api-reference#aibehaviour). AIBehaviour derives from the Interface IInitAI, which requires the AIBehaviour to implement the **MyPlayerUpdate()**. This function is triggered inside the LateUpdate() function of the **AIController**. Inside MyPlayerUpdate(), the MyPlayer property is set by requesting the related player object from the GameState singleton:

```csharp
public virtual void MyPlayerUpdate()
{
    if (m_gmcState.beastEntity != null)
    {
        m_myPlayer = GameState.GetPlayer(m_myId);
    }
}
```

## Events

Events are part of the GameState. These are already documented in this [section](ai-events).