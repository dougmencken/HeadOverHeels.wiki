### Q : Once the game has started, how to quit it and return to the menus?

A :
Once the game begins, you can’t quit it. Ever. Wahaha! 😁

And really, the “**pause**” key is what you’re lookin’ for. By default it’s [ **m** ]† but can be redefined

![keys.png](https://github.com/dougmencken/HeadOverHeels/assets/3457110/d85018e9-848b-410b-93f3-c3b1163806d0)

† _And if you’re wondering why I designated (M) for pause, you’ve never seen [a ZX Spectrum keyboard](https://retrorepairsandrefurbs.files.wordpress.com/2021/07/img_6053.jpg)_ 😏
![m for pause](https://github.com/dougmencken/HeadOverHeels/assets/3457110/d71be740-19f6-4230-846e-6b5732736648)

When the game is paused, the “**escape**” [ **esc** ] key finishes the game and brings the player back to the menus

![pause.png](https://github.com/dougmencken/HeadOverHeels/assets/3457110/e8857779-4fe6-404e-a80d-7ab3d0cd9d24)

### Q : How do I save my game progress?

A :
To save the current in-game progress, you either eat the **reincarnation fish** ![reincarnation-fish](https://raw.githubusercontent.com/dougmencken/HeadOverHeels/master/gamedata/gfx/item.png/fish.png) found in some game rooms _exactly [like in the original Ritman and Drummond’s game](https://ia800604.us.archive.org/view_archive.php?archive=/1/items/World_of_Spectrum_June_2017_Mirror/World%20of%20Spectrum%20June%202017%20Mirror.zip&file=World%20of%20Spectrum%20June%202017%20Mirror/sinclair/games-info/h/HeadOverHeels.txt)_
```
Reincarnation Fish
------------------
The strangest animal in the known universe! This fish likes to be eaten!
There have been cases of it jumping onto plates! But there is more: when you
eat one, its prodigious memory remembers everything about you. Its memory is
so good that if you die at some later date, you will be reincarnated at the
very place you ate the fish, and you will even have the taste still in your
mouth! How a fish can remember anything when its been eaten has never been
successfully explained. You must be very careful to check that the fish is
alive and wriggling as dead fish decompose very quickly and it rapidly
turns so poisonous that a single lick can kill.
WARNING: Even living reincarnation fish taste horrible!
```
or either [cheat](https://github.com/dougmencken/HeadOverHeels/wiki/%E2%80%9C-Magic-%E2%80%9D-keys) with [ alt ] & [ shift ] & [ s ]

![saving-cyclingcolor](https://github.com/dougmencken/HeadOverHeels/assets/3457110/81fa9b40-113f-4af6-8eb1-66667ef7e4ff)

In addition to that, for some testing-only (and no other! ;) purposes, the initial rooms can be set as the arguments to the game’s binary
```
--head-room=(value) — the room's file name where Head begins the game, =blacktooth1head.xml by default
--heels-room=(value) — the room's file name where Heels begins the game, =blacktooth23heels.xml by default
```
implying that you know which room is described by which file [somewhere deep in ``gamedata/map``](https://github.com/dougmencken/HeadOverHeels/tree/master/gamedata/map)