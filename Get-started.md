## Terminology
First of all, let me explain some terminology.

### Node
A node is a block in a graph. A node can do mostly anything, and can be customized. [Here is how to write a node](https://github.com/StutteA/hiVN/wiki/Writing-nodes) and [here is a list of all nodes](https://github.com/StutteA/hiVN/wiki/List-of-nodes).

### Port
A port can be an input or output. To create an input node write "[Input] public portType portName" where you would write your other public variables. Switch out "[Input]" to "[Output]" to make it an output port. They will appear in the order they are declared. Most Nodes will use a bool output port called next and a bool input port called prev. Here is how they would look in code. You may ask why they are the nodes bool ports. Answer is that for this system the type of port means nothing, and bool is simply what I choose to use. 

```c#
[Input] public bool prev;
[Output] public bool next;
```

### Graph
A graph contains all of the nodes and the connections between them. You put out all of the nodes and connect them here.
The hiVN system uses a class called DialogueGraph as base has the classes SubGraph and MasterGraph. Mastergraph contains variables and textvariables that can be used by nodes or the reader.

### Reader
A reader is what does the fancy stuff. It takes the data from the graphs and put's it onto the screen, or into the scene. If you want to change how text and other things are displayed then you probably want to write a [custom reader](https://github.com/StutteA/hiVN/wiki/Custom-reader).

### Variables and TextVariables
A Variable is used to keep track of what has happened in the past, and used to go to different dialogue branches.
A TextVariable can be used by the reader to insert variables into the text.


# Actually getting started
If you don't care about writing custom nodes, or writing custom readers or whatever, you can just use the default system that is already implemented. Whatever you want to do, just follow along and you will soon have gotten started.

## Installation
Download this as a zip. Then extract that zip into your Unity assets. You can also download it on [itch.io]() if you want to. Thats it for installation.

## Creating a MasterGraph and adding your first nodes.
![Creating a MasterGraph](https://user-images.githubusercontent.com/64695616/82329119-1f4c3200-99e1-11ea-97f0-0fd8353f0796.png)

Doubleclick the asset created to open it in the graph editor. In the inspector you can see the a list of nodes, a list of variables and a list of textvariables. 

I recommend you to open the Scene called "Scene" now. In it you have the default reader all set up for you.

Now add the node "Start", you find it under basic. In each graph you need to have one StartNode. No more, no less. 
After the start node you can put out whatever nodes you like. There is a thing to keep in mind though; every output port **need to be connected to an input port**. If you don't then you will get errors thrown at you. Now how do you stop the chain? You add the stop node.

To use, for example, the dialogue or show character node you need to have created a character. Here is how you do it:

![Adding character](https://user-images.githubusercontent.com/64695616/82340169-3134d180-99ef-11ea-9e74-32c06d499d0c.png)

Press the play button and there you are. You can click the screen or buttons to proceed through the dialogue. Quickest way to understand what is going on is to simply experiment and see what you can do.