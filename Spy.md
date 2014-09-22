![Spy](http://classicfortress.net/images/spy.png "Spy")

The Spy is a master of disguises. He can kill any player in one hit by stabbing them in the back. While he is a great assassin, he is also very easy to kill once he is discovered by the enemy team, since he does very little damage against an enemy who is facing him.

Property | Rating
--- | ---
**Role** | Support
**Damage** | ![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-empty.png)
**Armor** | ![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-empty.png)![](http://classicfortress.net/images/star-empty.png)![](http://classicfortress.net/images/star-empty.png)
**Speed** | ![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-empty.png)![](http://classicfortress.net/images/star-empty.png)![](http://classicfortress.net/images/star-empty.png)

## Class specific bindings
Key | Command | Description
--- | --- | ---
**1** | `impulse 1` | *Equip [Tranquiliser Gun](Tranquiliser-Gun)*
**2** | `impulse 2` | *Equip [Super Shotgun](Super-Shotgun)*
**3** | `impulse 3` | *Equip [Nailgun](Nailgun)*
**4** | `impulse 4` | *Equip [Knife](Knife)*
**5** | `impulse 5` | *Disguise menu*
**e** | `special` | *Silently feign death*
**mouse2** | `+gren1` | *Throw a [Hand Grenade](Hand-Grenade)*
**f** | `+gren2` | *Throw [Gas Grenade](Gas-Grenade)*

## Class specific aliases
Alias | Description
--- | ---
`feign` | *Feign death*
`sfeign` | *Silently feign death*
`dlast` | *Disguise as last used disguise*
`dreset` | *Reset disguise*
`denemy` | *Disguise as enemy team*
`dblue` | *Disguise as blue team*
`dred` | *Disguise as red team*
`dyellow` | *Disguise as yellow team*
`dgreen` | *Disguise as green team*
`dscout` | *Disguise as [Scout](Scout)*
`dsniper` | *Disguise as [Sniper](Sniper)*
`dsoldier` | *Disguise as [Soldier](Soldier)*
`ddemoman` | *Disguise as [Demolitions Man](Demolitions-Man)*
`dmedic` | *Disguise as [Combat Medic](Combat-Medic)*
`dhwguy` | *Disguise as [Heavy Weapons Guy](Heavy-Weapons-Guy)*
`dpyro` | *Disguise as [Pyro](Pyro)*
`dengineer` | *Disguise as [Engineer](Engineer)*

## Creating your own disguise aliases
If you want to make an alias that can be used to disguise as a specific class and color, use the following alias template:

    # disguise as team, then as class
    alias <aliasname> "d<team>; wait; d<class>"
    # disguise as class, then as team
    alias <aliasname> "d<class>; wait; d<team>"

### Example "Blue Sniper"
    alias bsniper "dblue; wait; dsniper"