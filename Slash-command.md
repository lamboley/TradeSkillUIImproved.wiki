TradeSkillUIImproved provide 7 slashs commands. 4 of them are used for managing the blacklist database, 2 of them are for controlling the height of the tradeskill UI and the last one is used for displayng the version of the addon.

```
/tsuii addBL recipeID
```

The `addBL` command will add a recipe in the blacklist. If you want to hide a recipe, this is the command you are looking for. For example, if I want to hide the recipe **Smelt Copper** you should do `/tsuii addBL 2657`. If the tradeskill UI was opened, you have to close it and reopen if for change take effect.

```
/tsuii delBL recipeID
```

The `delBL` command will remove a recipe if he exist in the blaclist. If you want to show a recipe you have hided, this his the command you are looking for. For example, if I want to show **Smelt Copper** again, you should do `/tsuii delBL 2657`. If the tradeskill UI was opened, you have to close it and reopen if for change take effect.

```
/tsuii showBL [substring]
```

The showBL commande with no argument will print in chat the content of the blacklist in the format index,recipeID,recipeName. If an argument his given, he will be used as a case sensitive pattern and will be checked in recipeID and nameRecipe. For example if we do /tsuii showBL tu, all recipe which have 'tu' in there name or in the recipeID will be displayed.

```
/tsuii isBL recipeID
```

The 'isBL' command will print in chat if the recipe is in the blacklist or not.

```
/tsuii setSize 30
```

Allow to change the height of the tradeskill UI. The default value for the blizzard's tradeskillUI is 25. This addon change it to 55 by default.

```
/tsuii getSize
```

Print in chat the value of the height of the tradeskill UI.

```
/tsuii version
```

Print the version of the addon in the chat frame.