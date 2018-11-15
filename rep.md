# Network representation in Nets

The Python library Nets supports basic operations with networks based on graph representation. Each node/link has its id. If a link id is not specified by a user it is determined by Nets.

The library Nets is based on an object Network containing three dictionaries:
  * graph { keys are general properties of a network. System properties: network, title, simple, directed, multirel,
mode, temporal, meta, nNodes, nArcs, nEdges, time, etc. User properties: nWeak, planar, etc.
  * nodes { keys are ids of nodes. A value is a list of four
dictionaries: [ edgeStar, inArcStar, outArcStar, nodeProperties ] . Each star is again a dictionary that has for keys ids of
neighboring nodes and for values lists of link ids.
  * links { keys are ids of links. A value is a list [ nodeId1, nodeId2, directed, relId, linkProperties ] where linkProperties is a dictionary of weights.