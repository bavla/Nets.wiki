# Network representation in Nets

The Python library Nets supports basic operations with networks based on graph representation. Each node/link has its id. If a link id is not specified by a user it is determined by Nets.

The library Nets is based on an object Network containing three dictionaries:
  * graph { keys are general properties of a network. System properties: network, title, simple, directed, multirel,
mode, temporal, meta, nNodes, nArcs, nEdges, time, etc. User properties: nWeak, planar, etc.
  * nodes { keys are ids of nodes. A value is a list of four
dictionaries: [ edgeStar, inArcStar, outArcStar, nodeProperties ] . Each star is again a dictionary that has for keys ids of
neighboring nodes and for values lists of link ids.
  * links { keys are ids of links. A value is a list [ nodeId1, nodeId2, directed, relId, linkProperties ] where linkProperties is a dictionary of weights.

## Creating a network

```
gdir = 'C:/users/batagelj/work/python/graph/Nets'
wdir = "C:/Users/batagelj/work/Python/graph/Nets/test"
import sys, os, re, datetime, json
sys.path = [gdir]+sys.path; os.chdir(wdir)
from Nets import Network as N
def makeNet():
   G = N()
   G.addNode(2); G.addNode(1); G.addNode(3); G.addNode(4)
   G.addEdge(2,4,{'w':3}); G.addArc(2,1,{'w':5});
   G.addArc(1,3,{'w':4}); G.addArc(2,3,{'w':6})
   G.addNode(5); G.addNode(6)
   i=G.addArc(5,3,{'w':5}); j=G.addEdge(2,4,{'w':7});
   G.addArc(1,6,{'w':8});G.addArc(1,3,{'w':5})
   return G
T = makeNet()
T.onCircle()
print(T)
T.draw(800,800,"Cornsilk")
T.savePajek('test.net')
```

```
Graph:
Nodes: [2, 1, 3, 4, 5, 6]
Links: ['E1(2, 4)', 'A2(2, 1)', 'A3(1, 3)', 'A4(2, 3)', 'A5(5, 3)', 'E6(2, 4)', 'A7(1, 6)', 'A8(1, 3)']
```
![Picture of network](https://github.com/bavla/Nets/blob/master/source/graphG.png)

```
>>> T._info
{'simple': False, 'mode': 1, 'multirel': False, 'temporal': False, 'Network': 'test',
 'title': 'Test', 'meta': [], 'legends': {}, 
 'required': {'nodes': ['id', 'mode', 'lab'], 'links': ['n1', 'n2', 'type']}}
>>> T._nodes
{2: [{4: [1, 6]}, {}, {1: [2], 3: [4]}, {'x': 0.5, 'y': 0.95}],
 1: [{}, {2: [2]}, {3: [3, 8], 6: [7]}, {'x': 0.8897114317029974, 'y': 0.7250000000000001}],
 3: [{}, {1: [3, 8], 2: [4], 5: [5]}, {}, {'x': 0.8897114317029975, 'y': 0.27500000000000013}],
 4: [{2: [1, 6]}, {}, {}, {'x': 0.5, 'y': 0.04999999999999999}],
 5: [{}, {}, {3: [5]}, {'x': 0.11028856829700273, 'y': 0.2749999999999998}],
 6: [{}, {1: [7]}, {}, {'x': 0.1102885682970024, 'y': 0.7249999999999996}]}
>>> T._links
{1: [2, 4, False, None, {'w': 3}], 2: [2, 1, True, None, {'w': 5}], 
 3: [1, 3, True, None, {'w': 4}], 4: [2, 3, True, None, {'w': 6}],
 5: [5, 3, True, None, {'w': 5}], 6: [2, 4, False, None, {'w': 7}], 
 7: [1, 6, True, None, {'w': 8}], 8: [1, 3, True, None, {'w': 5}]}
>>> 
˙˙˙

