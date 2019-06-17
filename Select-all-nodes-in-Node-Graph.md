```
from NatronGui import *
import NatronEngine

# all nodes get selected #
allNodes = app.selectAllNodes(app)

currentNode = app.getSelectedNodes()

for node in currentNode:
	do your stuff...

``` 