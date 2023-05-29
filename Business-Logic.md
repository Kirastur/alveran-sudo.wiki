## Invocation
Simply execute the command "/alveran" with no parameters.

## Condition
The action (see below) takes place when an entitled source executes the command.

The action is player-related. All players fullfilling the following two conditions are affected by the action:

1. The Player must stay in a specific region (Conscious decision)
1. Player must have a specific "can get" permission (Authorization)

Furthermore at least on "grantor" player must also stay in this region. Grantor and requester can be the same player.

## Action
When the conditions are fullfilled, the player receives a "blessing". In technical terms, the player is temporary added to a LuckPerms group.

## Notifications
Every time the player gets this specific LuckPerms group membership, a whisper is sent to the player, regardless if the membership was received by the action above or manually by a LuckPerms command. You can configure if also a whisper should be sent when the player looses the group membership, e.g. after the time runs out. Optionally you can play a sound.

## Automation
Instead of manually entering the "/alveran" command, you can place a pressure plate inside the region. When a player presses this plate, the blessing is requested (check the conditions and fulfill the action).
