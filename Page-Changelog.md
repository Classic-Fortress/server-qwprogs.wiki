# Changelog

## New features

Grenade timers.<br>
Grenade slot switching.<br>
Weapon slots (1-4).<br>
Next/previous weapon.<br>
Last weapon.<br>
Sensitivity scaling upon sniper zooming.<br>
Sniper zoom key which zooms in regardless of sniper rifle status (setinfo zk 1).<br>
Two sniper zoom modes (2x and 4x) which can be manually set with setinfo z2x and z4x.<br>
Reverse sniper zoom order with setinfo zr 1.<br>
New scout scanner menu.<br>
New demoman detpack menu.<br>
New sentry gun rotation menu.<br>
Stop building/disguising upon pressing "last weapon" bind.<br>

## Improved

Improved consistent grammar.<br>
Remember current weapon and last weapon after dying.<br>
Team player count in team selection menu.<br>
Sniper smooth zooming is now a lot faster (disable smooth zooming with setinfo zi 1).<br>
More responsive menus (rewritten menu code).<br>
No more sbar blinking (rewritten sbar code).<br>
Revised dispenser use menu.<br>
Revised sentry gun menu.<br>
Revised engineer build menu.<br>
Revised spy disguise menu.<br>
Overall improved menus.<br>
Allow engineer build menu to be opened even while in the air.<br>
Engineers can now only dismantle their own buildings.<br>
Engineer dismantle messages show how many cells you got back.<br>

## Changed

Max 6 active demoman pipes allowed (down from 7).<br>
No limit to team pipes/flares/ammoboxes.<br>
Engineer can only rotate own sentry.<br>
Remove decimals from sentry gun status.<br>
Class configs are now executed from /fortress/classes/ subdirectory.<br>
Allow team changing.<br>
Any non-valid impulse now closes the active menu.<br>

## Removed

Removed weapon messages for weapons without weapon modes.<br>
Removed bioweapon (merged into medikit).<br>
Removed grapple hook.<br>
Removed birthday mode.<br>
Removed engineer mortar (not used anymore).<br>
Removed bindings menu.<br>
Removed class help.<br>

## Fixed

Fixed the spamming weapon messages (e.g. Tranquiliser gun selected).<br>
Fixed the sentry gun menu to not close prematurely.<br>
Fixed broken ammo display.<br>
Fixed endless intermission bug.<br>
Fixed bug where players got stuck in intermission mode upon map change and hence could not respawn.<br>
Major code cleanup and rewrites.<br>