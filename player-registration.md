# Player Registration

The registration of each player is the most important dependency of launching a match. This section of the documentation describes the flow of joining a lobby till the match itself commences.

## Flow of joining a match

This diagram describes the flow of how human players are connecting to a match. This part is essential to gather information for the player list, which is maintained by the server. It is also important, that each client has a unique ID. This flow takes care that everything is set accordingly before the match is launched.

![Player Registration Flow](images/technical/playerRegistrationFlow.png "Player Registration Flow")

Everything what happens before the actual match is refereed to as **PreMatch**.  The major task is to gather all the relevant information for the **GameController**. The PlayerRegistrationService is in charge of maintaining that information. The information does not get completed by the PlayerRegistrationService. The PlayerReadyController records the player's status about being ready to start (i.e. clicking the ready button in the lobby). The remaining piece of information is the entity of each player. This infomation gets gathered during the CoreMatch scene by the  PlayerEntityAttacher.

During the match, the MatchFlowControl stes the players' game states.