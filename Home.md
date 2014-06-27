# Welcome to Classic Fortress

Classic Fortress is an attempt to revitalize the old Team Fortress mod. Contrary to popular belief, Team Fortress for QuakeWorld was the first Team Fortress mod (not Team Fortress Classic, which was a remake for Half-Life). Classic Fortress aims to deliver a complete experience with all parts of the user experience carefully improved without altering the authentic gaming experience of the game. We have improved the server-side modification by rewriting large amounts of code, fixing bugs and adding improvements that make the gaming experience better and more like modern games. If you are unfamiliar with the Team Fortress franchise, please browse our wiki for a few minutes before connecting to a server. Old Team Fortress players might wonder [what's new in Classic Fortress?](https://github.com/Classic-Fortress/server-qwprogs/wiki/What's-new%3F)

## Default bindings
### Movement
Key | Command | Description
--- | --- | ---
**w** | `+forward` | *Move forward*
**s** | `+back` | *Move backward*
**a** | `+moveleft` | *Strafe left*
**d** | `+moveright` | *Strafe right*
**spacebar** | `+jump` | *Jump/swim up*

### Weapon handling
Key | Command | Description
--- | --- | ---
**mouse1** | `+attack` | *Fire equipped weapon*
**mwheelup** | `weapprev` | *Equip previous weapon*
**mwheeldown** | `weapnext` | *Equip next weapon*
**q** | `weaplast` | *Equip last weapon*
**r** | `reload` | *Reload equipped weapon (if possible)*
**1** | `impulse 1` | *Weapon slot 1 / primary weapon*
**2** | `impulse 2` | *Weapon slot 2 / secondary weapon*
**3** | `impulse 3` | *Weapon slot 3*
**4** | `impulse 4` | *Weapon slot 4 / melee weapon*

### Grenade handling
Key | Command | Description
--- | --- | ---
**mouse2** | `+gren1` | *Throw primary grenade*
**f** | `+gren2` | *Throw secondary grenade*
**shift** | `grenswitch` | *Switch between primary/secondary grenade*

### Class dependent bindings
Key | Command | Description
--- | --- | ---
**e** | `special` | *Class special ([scout](https://github.com/Classic-Fortress/server-qwprogs/wiki/Scout), [sniper](https://github.com/Classic-Fortress/server-qwprogs/wiki/Sniper), [demoman](https://github.com/Classic-Fortress/server-qwprogs/wiki/Demolitions-Man) and [engineer](https://github.com/Classic-Fortress/server-qwprogs/wiki/Engineer))*
**5** | `impulse 5` | *Class menu ([scout](https://github.com/Classic-Fortress/server-qwprogs/wiki/Scout), [demoman](https://github.com/Classic-Fortress/server-qwprogs/wiki/Demolitions-Man), [spy](https://github.com/Classic-Fortress/server-qwprogs/wiki/Spy) and [engineer](https://github.com/Classic-Fortress/server-qwprogs/wiki/Engineer))*

[View all default bindings](https://github.com/Classic-Fortress/server-qwprogs/wiki/Default-bindings)<br>

## Classes
Name | Command | Role | Damage | Armor | Speed
--- | --- | --- | --- | --- | ---
[Scout](https://github.com/Classic-Fortress/server-qwprogs/wiki/Scout) | `scout` | Offensive | ![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-empty.png)![](http://classicfortress.net/images/star-empty.png)![](http://classicfortress.net/images/star-empty.png)![](http://classicfortress.net/images/star-empty.png) | ![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-empty.png)![](http://classicfortress.net/images/star-empty.png)![](http://classicfortress.net/images/star-empty.png)![](http://classicfortress.net/images/star-empty.png) | ![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)
[Soldier](https://github.com/Classic-Fortress/server-qwprogs/wiki/Soldier) | `soldier` | Offensive | ![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-empty.png) | ![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png) | ![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-empty.png)![](http://classicfortress.net/images/star-empty.png)![](http://classicfortress.net/images/star-empty.png)![](http://classicfortress.net/images/star-empty.png)
[Pyromaniac](https://github.com/Classic-Fortress/server-qwprogs/wiki/Pyromaniac) | `pyro` | Offensive | ![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-empty.png) | ![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-empty.png) | ![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-empty.png)![](http://classicfortress.net/images/star-empty.png)![](http://classicfortress.net/images/star-empty.png)
[Demoman](https://github.com/Classic-Fortress/server-qwprogs/wiki/Demolitions-Man) | `demoman` | Defensive | ![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-empty.png) | ![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-empty.png)![](http://classicfortress.net/images/star-empty.png) | ![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-empty.png)![](http://classicfortress.net/images/star-empty.png)![](http://classicfortress.net/images/star-empty.png)
[Engineer](https://github.com/Classic-Fortress/server-qwprogs/wiki/Engineer) | `engineer` | Defensive | ![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-empty.png) | ![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-empty.png)![](http://classicfortress.net/images/star-empty.png)![](http://classicfortress.net/images/star-empty.png)![](http://classicfortress.net/images/star-empty.png) | ![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-empty.png)![](http://classicfortress.net/images/star-empty.png)![](http://classicfortress.net/images/star-empty.png)
[HWGuy](https://github.com/Classic-Fortress/server-qwprogs/wiki/Heavy-Weapons-Guy) | `hwguy` | Defensive | ![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png) | ![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png) | ![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-empty.png)![](http://classicfortress.net/images/star-empty.png)![](http://classicfortress.net/images/star-empty.png)![](http://classicfortress.net/images/star-empty.png)
[Medic](https://github.com/Classic-Fortress/server-qwprogs/wiki/Combat-Medic) | `medic` | Support | ![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-empty.png)![](http://classicfortress.net/images/star-empty.png) | ![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-empty.png)![](http://classicfortress.net/images/star-empty.png)![](http://classicfortress.net/images/star-empty.png) | ![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-empty.png)![](http://classicfortress.net/images/star-empty.png)
[Sniper](https://github.com/Classic-Fortress/server-qwprogs/wiki/Sniper) | `sniper` | Support | ![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png) | ![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-empty.png)![](http://classicfortress.net/images/star-empty.png)![](http://classicfortress.net/images/star-empty.png)![](http://classicfortress.net/images/star-empty.png) | ![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-empty.png)![](http://classicfortress.net/images/star-empty.png)![](http://classicfortress.net/images/star-empty.png)
[Spy](https://github.com/Classic-Fortress/server-qwprogs/wiki/Spy) | `spy` | Support | ![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-empty.png) | ![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-empty.png)![](http://classicfortress.net/images/star-empty.png)![](http://classicfortress.net/images/star-empty.png) | ![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-gold.png)![](http://classicfortress.net/images/star-empty.png)![](http://classicfortress.net/images/star-empty.png)![](http://classicfortress.net/images/star-empty.png)

## Further reading
[Useful aliases](https://github.com/Classic-Fortress/server-qwprogs/wiki/Useful-aliases)<br>
[Useful settings](https://github.com/Classic-Fortress/server-qwprogs/wiki/Useful-settings)