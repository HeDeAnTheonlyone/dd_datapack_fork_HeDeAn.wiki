# This page shows and explains all free-to-use scoreboards

At the moment there are 5 different scoreboards that can be freely used(as long as it makes sense to use them). If you create a new one please write an explanation for it in this list.

##

`player.id` is the id of the _player_, players get a unique id assigned as soon as they join the world!

##

`temp` is a temporary storage for scores. Temporary means that the scores will be used in the same function or tick at least. If you need to store the score longer than that you should use another unique scoreboard

##

`timer<number>` is a timer. If you need a timer more just add one in "main:load.mcfunction". Please keep the timer name format the same: the word timer with a number directly attached

##

`c.id` is the id of the _cosmetic entity_ (aec, ridden by armor stand), the ce automatically gets the same id assigned the player that spawned it had too

##

`c.cosmetics` can be used for everything that doesn't require to be assigned to specific entities (ex. countdowns) and can use `fakeplayers`, currently only used by `%rotation`