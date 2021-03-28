This plugin has a simple API. The API can be used to call Alveran from other plugins.

Get the API object with `AlveranAPI alveranAPI = AlveranProvider.getAPI();`

### boolean performBlessing(World)
Executes the blessing, the same as calling the "/alveran" command. (return: true=OK, false=ERROR)

### boolean unblessPlayer(Player, Boolean supressWarnings)
Removes the blessing from the given player.  (return: true=OK, false=ERROR)

### boolean isPlayerBlessed(Player)
return: true = Player has blessing (_is groupmember_), false = has not 

