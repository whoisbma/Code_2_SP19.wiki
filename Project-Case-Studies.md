The following projects are included to give you some ideas for how to think about projects of similar scope, and are all excellent starting points for thinking about what you can do for your final project this semester. 

In general, I strongly recommend pursuing a small game or digital toy, interactive data visualization, or narrative experience. Each of these topics will allow you to dive into the concepts from this course in a very concrete way, and are all very do-able in the time frame.

This week I want to introduce a few small games that connect to the topics we've been covering. Each image links to a youtube video where you can see the game in action:

### Electroplankton
_audio, physics_

[![Electroplankton](https://img.youtube.com/vi/ttFoK8BTXM4/0.jpg)](https://youtu.be/ttFoK8BTXM4)

Electroplankton is a Nintendo DS game that is more of a series of small digital musical interactive systems. The user can modify the state of the system, which results in changes in musical output. See the game mode in the video above starting around 1:29 - the user changes the angle of the leaves. Small tadpoles are launched out of the leaf on the left and use basic physics to bounce off any leaves it touches. Depending on the angle of the leaf, the impact creates different notes. There are some other things going on as well, see if you can decipher them. 

This game is a good candidate for being possibly recreated in Processing. Musical notes could be stored as individual mp3 samples that could be recorded from digital audio software or downloaded from the internet. The tadpole's physics are pretty straightforward, but a little more work would be required to get it bouncing off the leaves at the correct angles, or a more sophisticated physics library like Box2D could be used. Based on the angle of the leaves, the sketch could play different notes.

### Mom Hid My Game
_narrative, state_

[![Mom Hid My Game](https://img.youtube.com/vi/qdqti93LbRo/0.jpg)](https://youtu.be/qdqti93LbRo)

This game presents the player with a scenario and items to click on, in order to help the game character find what he's looking for. This kind of simple point-and-click game is a good candidate for using external data as well as state. A game like this could store information about each level in an external json file - for example, messages associated with clickable areas for each level.

### Sunburn
_physics, data_

[![Sunburn](https://img.youtube.com/vi/K3TMsJQ6Pns/0.jpg)](https://youtu.be/K3TMsJQ6Pns)

This game uses physics extensively. The goal of each level is to pick up all the characters then fling yourselves into the sun. (dark, yes) The game uses physics to handle the chain of characters as well as the attraction forces of gravity. Additionally, something similar to a game like this could make good use of external data - for example, the position of the level elements for each level.

### Eufloria
_forces, recursion_

[![Eufloria](https://img.youtube.com/vi/SVMgbIC2D8w/0.jpg)](https://youtu.be/SVMgbIC2D8w)

You should recognize the recursive tree right away hopefully. This game combines mover objects with a recursive tree technique, growing the mover objects as the tree's "leaves".

### Osmos
_forces_

[![Osmos](https://img.youtube.com/vi/jrzhlTn1_ds/0.jpg)](https://youtu.be/jrzhlTn1_ds)

Osmos is a great example of using 2d forces. You move your 'mote' character around the screen by ejecting parts of your own mass in the opposite direction. This adds a resultant force on you. Picking up more mass reduces the impact forces have on you.
