![Detpack](http://classicfortress.net/images/detpack.png "Detpack")

The Detpack is an explosive used by the [Demolitions Man](Demolitions-Man). It can be set to explode anywhere between 5 and 255 seconds after setting it up, which takes 4 seconds to complete. When it explodes, anyone within range (about 4 times as long as a regular grenade) will be instantly killed. Only a [Scout](Scout) can disarm the detpack, by standing on top of it for about 3 seconds.

## Related aliases

Alias | Description
--- | ---
``+det5`` | Sets the detpack for 5 seconds
``+det20`` | Sets the detpack for 20 seconds
``+det50`` | Sets the detpack for 50 seconds
``+det255`` | Sets the detpack for 255 seconds

## More information

A Detpack can be manually set without the ``+detX`` aliases, by using ``impulse 168`` (Detpack pre-impulse) followed by ``impulse <seconds>`` (seconds until detonation). The placement of the Detpack can be cancelled with ``impulse 169``. This can be compiled into an alias, if you prefer other time settings than the aliases provided.

### Examples

``alias +det78 "impulse 168; wait; impulse 78"``<br>
``alias -det78 "impulse 169"``<br>
>This sets a Detpack to explode in 78 seconds using the alias ``+det78``.

``alias det56 "impulse 168; wait; impulse 56"``<br>
>This alias sets a Detpack to explode i 56 seconds, with no chance to stop the procedure.