Here is how write a reader!

There are a few parts of a reader:
* The graph
* A "Next" part
* A "Start" part

## The graph
The graph is simply a field holding a MasterGraph. It should hold a MasterGraph. Here is the code:
```c#
public MasterGraph graph;
```

## Start part
The start part should be called in awake, and used to set up the graph so it is at the right point in the graph. After calling StartGraph you usually want to call Next.
```c#
public void StartGraph()
{
    graph.StartGraph();
}
```

## Next part
This is where the magic happens. It reads the graph and displays what has been read.

First of all, you want to go a step forward to the next node in the graph. The MasterGraph has a function named Continue that you can call, and it will call continue on the node which the graph currently is at. Here is the code: 

```c#
public void Next()
{
    graph.Continue();
}
```

After you have gone forward through the dialogue you probably want to read what the node says. The MasterGraph has a function named Read that returns an object (not a GameObject, this is a different thing) which can be basically anything. So let's put what the graph returns into a variable. Here is how the code should look now:

```c#
public void Next()
{
    graph.Continue();

    object read = graph.Read();
}
```

So now we have a variable read, that contains what the node has returned. The system is made so that every node either returns their own special class or null. To see what each node returns then have a look [here](https://github.com/StutteA/hiVN/wiki/Node-returns). Let's make this read data from a TextReturn.
To check what class read is write "read is TextReturn". That will return true if read is a TextReturn. Here is how the code should look when we have added a check to see if read is a TextReturn:
```c#
public void Next()
{
    graph.Continue();

    object read = graph.Read();
    if (read is TextReturn)
    {

    }
}
```

Now you can do whatever you want with read. But for now, let's just debug the text that the TextReturn returns. So first cast the read to a TextReturn, and then debug the TextReturns text. Here is the function with that added:

```c#
public void Next()
{
    graph.Continue();

    object read = graph.Read();
    if (read is TextReturn)
    {
        TextReturn textReturn = (TextReturn)read;
        Debug.Log(textReturn.text);
    }
}
```

A good thing to do is to add a check to see if read is null. Or you can just smack else into it. Why do this? If the node does return null, it is a node that doesn't display something new on the screen, often a new node like the "change variable" node. When it doesn't show something on screen we want to call Next again, so it continues to a node that does something that we want to stop at. Let's say we have a bunch of nodes like this:

![Nodes in graph](https://user-images.githubusercontent.com/64695616/82345185-414faf80-99f5-11ea-9908-4b44863b50dc.png)

In this case, you don't want to stop at the "change variable" node. You want to continue to the next text/dialogue node.
So let's add that to the function. Here is all the code: 
```c#
using System;
using UnityEngine;

public class GraphReader : MonoBehaviour
{
    public MasterGraph graph;

    public void StartGraph()
    {
        graph.StartGraph();
        Next();
    }

    object read = graph.Read();
    if (read is TextReturn)
    {
        TextReturn textReturn = (TextReturn)read;
        Debug.Log(textReturn.text);
    }

    private void Awake()
    {
        StartGraph();
    }
}
```

That's the basics of creating your own reader! You can add to this as much as you like, but these are the most important.

The best way to learn out more is to look at the nodes and the default reader.