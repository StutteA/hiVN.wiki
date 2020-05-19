So how do you write your own node?
Let me break it down for you, and show you what more you can do.

A few things to keep in mind. This system is built upon xNode. You really don't need to know how xNode works to get started, but when you get more advaced you have to read from xNodes docs and the xNode sourcecode.

Begin by creating a node for xNode. 
![Creating a node for xNode](https://user-images.githubusercontent.com/64695616/82324176-82d26180-99d9-11ea-84db-02014f114bcc.png)

Then open up the script. It will look like this:
```c#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using XNode;

public class ExampleNode : Node {

	// Use this for initialization
	protected override void Init() {
		base.Init();
		
	}

	// Return the correct value of an output port when requested
	public override object GetValue(NodePort port) {
		return null; // Replace this
	}
}
```

Now either add "using hiVN" or put the class in the namespace hiVN. I'm going to put the class into the namesplace hiVN, and remove the two function in the class. Now it looks like this:
```c#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using XNode;

namespace hiVN
{
    public class ExampleNode : Node
    {

    }
}
```

There is a class that is called BaseNode. You need to derive the node from BaseNode make it work with the rest of the system, and you get two functions that you might want, or need to override.

The functions you can override are the Read, Continue and OnAtNode.

OnAtNode is called when the reader gets to that node. It is not used that often.

Read is called by the [reader](https://github.com/StutteA/hiVN/wiki/Reader) and it requires a return. Since the return is an object (not a GameObject, it's a big difference) you can return practically anything. The default reader uses the returns class to determine what it should do with the data.

Continue is called when the reader want's to proceed to the next node. Continue often uses the GetNext function in BaseNode, but as an example, the ChoiceNode overrides this function so it can choose which node to go to.
For the base of continue to work you need to have a port called "next". Now here is the new code:
```c#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using XNode;

namespace hiVN
{
    public class ExampleNode : BaseNode
    {
        [Output] public bool next;

        public override object Read()
        {
            return base.Read();
        }

        public override void Continue()
        {
            base.Continue();
        }
    }
}
```

If you want to be able to connect another node to this node, you also need an input port. All premade nodes uses a bool input named "prev". So let's add that, and now the code should look like this:
```c#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using XNode;

namespace hiVN
{
    public class ExampleNode : BaseNode
    {
        [Input] public bool prev;
        [Output] public bool next;

        public override object Read()
        {
            return base.Read();
        }

        public override void Continue()
        {
            base.Continue();
        }
    }
}
```

Now there will be some crossover with the reader you are using. Since the reader is what takes data from the graph it is very important what it gets back when calling Read. So let's make this node a node that returns text. 
For each node that returns something different than null you want the return to be a specific class. So let's add a TextReturn class that we can return. The class itself can contain any data, what actually matters is how the reader reads it. Let's add a public string to the TextReturn class, that the reader can use later. This is how the TextReturn class should look:

```c# 
public class TextReturn
{
    public string text;
}
```

Add a string field called text to the node. We will put this into the TextReturn later. And let's write create a new TextReturn and set the TextReturns text field to the nodes text fiels and return the TextReturn we just created instead of base.Read. The nodes class should look like this now:
```c#
public class ExampleNode : BaseNode
{
    [Input] public bool prev;
    [Output] public bool next;
    public string text;

    public override object Read()
    {
        TextReturn textReturn = new TextReturn();
        textReturn.text = text;
        return textReturn;
    }

    public override void Continue()
    {
        base.Continue();
    }
}
```

There is a more efficient way to do this though, and that is to create an initilizer function. An initilizer function is the function you call when you write "new ClassName()". We can use this and put in our own code, and can make it set fields in the class so we don't have to do it manually. Here is the initilizer function for TextReturn:
```c#
public TextReturn(string _text)
{
    text = _text;
}
```

let's also rewrite the Read function in the node so it uses the initializer we just wrote for the TextReturn class. And that's it for writing a node! There are a few things we can add and tweak, but this is now a functional node! Here is how the code should look:

```c#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using XNode;

namespace hiVN
{
    public class ExampleNode : BaseNode
    {
        [Input] public bool prev;
        [Output] public bool next;
        public string text;

        public override object Read()
        {
            return new TextReturn(text);
        }

        public override void Continue()
        {
            base.Continue();
        }
    }

    public class TextReturn
    {
        public string text;

        public TextReturn(string _text)
        {
            text = _text;
        }
    }
}
```

And here is how it should look when you add it into a graph:

![Example node](https://user-images.githubusercontent.com/64695616/82334331-1ca10b00-99e8-11ea-8603-b2af1682a5fd.png)

I'm not going to lie. It is really ugly, so let's make it look a bit better by adding a TextArea to the string (that is less about writing the actual node, and more about editor/nodeeditor scripting).
A quality of life thing we can add is a custom node menu. They change what the button that you create the node with says. Read about custom node menus [here](https://github.com/Siccity/xNode/wiki/Nodes#tips). 
Here is the final code: 
```c#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using XNode;

namespace hiVN
{
    [CreateNodeMenu("ExampleNode")]
    public class ExampleNode : BaseNode
    {
        [Input] public bool prev;
        [Output] public bool next;
        [TextArea(5,5)]
        public string text;

        public override object Read()
        {
            return new TextReturn(text);
        }

        public override void Continue()
        {
            base.Continue();
        }
    }

    public class TextReturn
    {
        public string text;

        public TextReturn(string _text)
        {
            text = _text;
        }
    }
}
```

And here is how it should look now:

![Better version of example node](https://user-images.githubusercontent.com/64695616/82335307-6f2ef700-99e9-11ea-9946-9071634af3a9.png)

Waaay better.

That's it for writing your own nodes! You can read more about custom node editors in xNode [here](https://github.com/Siccity/xNode/wiki/Node-Editors) and more about nodes in xNode [here](https://github.com/Siccity/xNode/wiki/Nodes)

