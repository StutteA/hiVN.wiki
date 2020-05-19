So how do you write your own node?
Let me break it down for you, and show you what more you can do.


Begin by creating a node for xNode. 
![Creating a node for xNode](https://user-images.githubusercontent.com/64695616/82324176-82d26180-99d9-11ea-84db-02014f114bcc.png)

Then open up the script. It will look like this:
```c#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using XNode;

public class ExampelNode : Node {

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
    public class ExampelNode : Node
    {

    }
}
```

There is a class that is called BaseNode. You need to derive the node from BaseNode make it work with the rest of the system, and you get two functions that you might want, or need to override.

The functions you can override are the Read and Continue.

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
    public class ExampelNode : BaseNode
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