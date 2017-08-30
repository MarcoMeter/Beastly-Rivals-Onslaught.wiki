# Player Abilities

Players may choose at least one ability before the match commences. The [BRO Shot](bro-shot) is player independent. The host of the match may enable or disable this ability.

## Blink

| Property | Value |
| -------- | -------- |
| Cooldown   | 20s + Duration   |
| Teleport Duration  | 2s   |

Blink allows the player to teleport to any location on the pitch based on the mouse's position. The teleport starts and ends with an animation which prevents other actions such as movement.

## Ice Puddle

| Property | Value |
| -------- | -------- |
| Cooldown   | 20s + Duration   |
| Duration  | 5s   |
| AOE | 2.5 times the area of the beast |
| Max Force Impact | x3 |

The player can place an ice puddle anywhere on the pitch. Players' and the beast's forces get highly increased as long as they are on the ice. After leaving the ice, the force exponentially gets decreased back to the normal behavior. It should provide a slippery experience.

## Mud Puddle

| Property | Value |
| -------- | -------- |
| Cooldown   | 20s + Duration   |
| Duration  | 4s   |
| AOE | 2.5 times the area of the beast |
| Max Force Impact | x3 |

The player can place a mud puddle anywhere on the pitch. Players' and the beast's forces get strongly decreased as long as they are in the puddle. After leaving the mud, the force exponentially gets increased back to the normal behavior. It should provide an experience which feels like getting stuck.

## Wall

| Property | Value |
| -------- | -------- |
| Cooldown   | 20s + Duration   |
| Duration  | 4s   |
| AOE | 2 times the area of the beast |

The player can place a wall anywhere on the pitch. The wall behaves like normal obstacle, which cannot be passed by the beast or the players. It should feel like some blocking experience.

## Bubble

| Property | Value |
| -------- | -------- |
| Cooldown   | 20s + Duration   |
| Duration  | 3s   |
| AOE | 2 times the area of the player |
| Max Force Impact | x -1 |

The player can instantly summon a bubble to protect him. On collisions with the beast or other players, the bubble will pop and will cause the colliding entity to bounce back. Invulnerability should be experienced.

## Summon Additional Beast

| Property | Value |
| -------- | -------- |
| Cooldown   | 30s + Duration   |
| Duration  | 5s   |

The player can summon another beast to the beast for a short amount of time. The beast will start out slow and inaccurate, but will accelerate much faster than the regular beast.