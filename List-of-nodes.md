Here is a list of all the node currently implemented.

## General
### Dialogue
![Image of dialoguenode](https://user-images.githubusercontent.com/64695616/82307082-2b73c780-99c0-11ea-9e30-7296c160c3eb.png)

The Dialogue/Text node is the node you will use the most. It takes in a character, which contains the name of the character and a color, which is used to color the node and if you use the default reader, it will also determine the color the characters name has.

### Choice
![Image of choicenode](https://user-images.githubusercontent.com/64695616/82307278-6d047280-99c0-11ea-918b-d3716c936846.png)

The choice node is the second most important node. It contains a list of up to ten different choices which the player can choose from. Each choice gets and out node which is used when that choice is picked.


## Basic
### Start
![Image of startnode](https://user-images.githubusercontent.com/64695616/82305636-2f064f00-99be-11ea-99f3-ab76e3add519.png)

The start node is where the graphs start the dialogue. A graph can only contain one start node, and will throw an error if more than one is put in.

### End
![Image of stopnode](https://user-images.githubusercontent.com/64695616/82305917-9fad6b80-99be-11ea-9deb-119d68e1679b.png)

This node makes shure everything is nicely tied up. You can have multiple nodes in one graph. If you have a node going out into nothing then you will get an error if you try to go that path. They are used to be clear with when the dialogue ends and it is used in subgaphs to tell the graph that the subgraph is done.


## Character
### Display character
![Image of displaycharacternode](https://user-images.githubusercontent.com/64695616/82308215-c325e580-99c1-11ea-820b-53f0131c4e76.png)

This displays a characters sprite. You need to have a sprite, if you don't then you will get an error. If you want to hide a sprite then use the hidecharacternode. You cannot use this without a character, if you don't have one you will be throw an error.

### Hide character
![Image of hidecharacternode](https://user-images.githubusercontent.com/64695616/82308219-c4efa900-99c1-11ea-8f6d-0bfc64784e90.png)

This node hides the character chosen.

### Hide all characters
![Image of hide all characters node](https://user-images.githubusercontent.com/64695616/82308221-c5883f80-99c1-11ea-8623-1e97e62c2cf9.png)

This hides all characters that are currently visible.


## Background
### Show background
![Image of showbackgroundnode](https://user-images.githubusercontent.com/64695616/82311420-f8cccd80-99c5-11ea-8672-c4dbca79d4ff.png)

Use this to show a background. If you want to stop showing the background use this node but don't put in a sprite.


## Control
### If
![Image of ifnode](https://user-images.githubusercontent.com/64695616/82311120-907dec00-99c5-11ea-8ca0-6f817fea8015.png)

Checks if the variables in the list are true or false. If the not box is ticked then it will check if the variable is false instead of true. If all of the variables with the not box ticked are false and all off the variables without the notbox ticked are true then it will continue through the True port. If you want to know how variables work take a look here. 

### Change variable
![Image of changevariblenode](https://user-images.githubusercontent.com/64695616/82312222-0df62c00-99c7-11ea-923a-82c39328124d.png)

Changes the value to either true or false. True if the box is ticked, false if the box is not.

### Reset variables
![Image of resetvariablesnode](https://user-images.githubusercontent.com/64695616/82312226-0f275900-99c7-11ea-8f51-246574848ac1.png)

Resets all variables to false.

### Event
![Image of eventnode](https://user-images.githubusercontent.com/64695616/82312235-12224980-99c7-11ea-9f26-c3085dfec568.png)

Calls the event with the name chosen. Read more about events ![here]().

### Subgraph
![Image of subgraphnode](https://user-images.githubusercontent.com/64695616/82312239-13537680-99c7-11ea-95c0-b4c47c2e3740.png)

Goes into a subgraph. Subgraphs are very useful for staying organised. A subgraph has to be of type DialogueGraph.



Note: sample assets from [Liah](https://liah0227.itch.io/) and [Konett](https://konett.itch.io/)
