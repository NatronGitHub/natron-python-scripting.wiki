```
from NatronGui import *
import NatronEngine

# all nodes get selected #
allNodes = app.selectAllNodes(app)

# all nodes are stored in a list called 'currentNodes' #
currentNodes = app.getSelectedNodes()

# now we can cycle through all nodes to do whatever we want #
for node in currentNodes:
	do your stuff...

``` 