# Actions
The options for the actions and the defaults can be found below.

All actions that have numbers as a string support the use of calculation from the event data.

All actions have the `"target": "self"` property, it can be `"self"`, `"random"` or any player name.

## Heal Player

Heals the player with the amount specified, 0 = full heal, negative value removes health
```json
{
	"type": "heal_player",
	"amount": "100"
}
```

## Inventory Bomb
Dropps all the items in front of the player
```json
{
	"type": "inventory_bomb",
	"spread": 200
}
```
`spread` is a range the is can randomize in front of the player to place the items

## Move Player
```json
{
	"type": "move_player",
	"amount": "10.0"
}
```

## Give Item

Gives an item to the player, if it doesn't fit in the inventory it's dropped.
```json
{
	"type": "give_item",
	"id": "IronIngot",
	"amount": "1",
	"drop": false,
	"spread": 200
}
```
`id` The id of the item to give to the player, a list of available items can be found [here](https://github.com/GoryMoon/SatisfactoryStreamIntegration/wiki/Item-ids)

`drop` If the item should be dropped in front of the player of given into the inventory

`spread` is a range the is can randomize in front of the player to place the items

## Spawn Mob
```json
{
	"type": "spawn_mob",
	"id": "SpaceRabbit",
	"amount": "1",
	"radius": 10
}
```
`id` The id of the mob to spawn, a list of available items can be found [here](https://github.com/GoryMoon/SatisfactoryStreamIntegration/wiki/Mob-ids)

`radius` The area around the player to spawn the mob in