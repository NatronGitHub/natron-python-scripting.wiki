```
from NatronGui import *
import NatronEngine


allNodes = app.selectAllNodes(app)
currentNode = app.getSelectedNodes()

for node in currentNode:
	do your stuff...

``` 