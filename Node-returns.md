Each node either returns a seperate class or null. Here are all the classes that are returned by the basic nodes:

### TextReturn
The most used return. It is returned by text/dialogue nodes. It contains:
* A Character named character. This is which character should say it. Is null if no character has been chosen.
* A string named text. This is the text that is fed into the text field of the node.

### ImageReturn
Used for displaying character images. Returned by the "show character", "hide character" and "hide all character" nodes. It contains:
* A Sprite named sprite which contain the sprite selected. Is null if no sprite is selected, or the node is a hide- or hide all characters node.
* A Character named character which contains the character selected. Is null if no character is selected, or the node is a hide- or hide all characters node.
* A bool named remove. Is true when the node is a hide character node.
* A bool named removeAll. Is true when the node is a hide all character node.
* A Imagepositions named pos. ImagePositions is an enum with the values prev, left, right and center.

### EventReturn
Used for executing events. Returned by the "event" node. It contains:
* A string named eventName. This is the name written into the node. 

### ChoiceReturn
Used for making choices. Returned by the "choice" node. It contains:
* A string array named strings. It contains all of the choices.
* A ChoiceNode named node. It is used when you want to proceed to the next node.

When you want to go to the next node you first have to set the nodes int answer to the choice that has been picked, then call Continue and it will go to the next node.

### BackgroundReturn
Used for setting the background. Returned by the background node. It contains:
* A Sprite named sprite. This is the sprite that has been selected in the node.

### string
This is reserved for special things, like the end node or the save node. When it is returned by the end node it contains  "__EndNode" an it contains "__Save" when it is returned from the save node.




