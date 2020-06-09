If you want to understand the default graph reader this is where you should have a look. Then I recommend simply reading what is happening in the script.

There are a bunch of fields which are public and are required by the default reader, without them there will be a lot of problems. The fields are:
* Visible in inspector:
  * A MasterGraph named graph. This is the graph where you take all the nodes and their data from. 
  * A TextMeshProUGUI named text. This should be the textbox. The box that displays what the characters are saying.
  * A TextMeshProUGUI named characterName. This is the text that displays the name of the character speaking.
  * An Image named background. This is the image that the background will set the sprite of.
  * A Vector2 named imageOffset. This is used to offset the charactersprites that are on screen.
  * A float named imageScale. This scales the images when they are put on screen.
  * An Image named choiceBackground. This image is set active when choices are displayed and then set inactive when a button is pressed.
  * A UnityEventList array named eventList. These are used to used to call events.
  * A GameObject named buttonPrefab. This is the prefab the reader will instantiate when returned a ChoiceReturn.
* Hidden from inspector:
  * An Image List named images. This are the images for charactersprites that are on screen.
  * A Button List named buttons. This are all the buttons instantiated by the reader when returned a ChoiceReturned. When a button is pressed all of the items are destroyed and the list cleared.




Note: sample assets from [Liah](https://liah0227.itch.io/) and [Konett](https://konett.itch.io/), and music from youtubes audio library.