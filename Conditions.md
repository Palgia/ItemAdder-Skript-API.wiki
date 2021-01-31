> **Conditions**

If block is a custom block

`(ia|itemadder) [custom]block %block% (exist[s])`

`(ia|itemadder) [custom]block %block% (does not exist[s])`

_Example: `If ia block target block of player exists`_

***

If item is a custom item

`(ia|itemadder) [custom]item %item% (exist[s])`

`(ia|itemadder) [custom]item %item% (does not exist[s])`

_Example: `If ia item tool of player exists`_

***

If crop is a custom crop

`(ia|itemadder) [custom]crop %block% (exist[s])`

`(ia|itemadder) [custom]crop %block% (does not exist[s])`

_Example: `If ia crop event-block exists`_

***

If entity is a furniture

`(ia|itemadder) [custom]furniture %entity% (exist[s])`

`(ia|itemadder) [custom]furniture %entity% (does not exist[s])`

_Example: `If ia furniture clicked entity exists`_

***

If entity is a custom mob

`(ia|itemadder) [custom]entity %entity% (exist[s])`

`(ia|itemadder) [custom]entity %entity% (does not exist[s])`

_Example: `If ia entity victim exists`_

***

If player has enough of custom item

`(ia|itemadder) %player% has %integer% of %text%`

_Example: `If ia player has 5 of "itemsadder:ruby"`_

***

If crop is fully grown

`(ia|itemadder) [custom]crop %block% (isn't|not) fully grown`

`(ia|itemadder) [custom]crop %block% (is) fully grown`

_Example: `If ia crop clicked block is fully grown"`_
