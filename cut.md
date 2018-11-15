# Cuts

Nov 15, 2018
```
= RESTART: C:\Users\batagelj\work\Python\WoS\SocNet\2018\Time\cite\start.pyw =
>>> AWi = WAi.transpose()
>>> Ci2 = Ci.one2twoMode()
>>> ACA = N.TQmultiply(N.TQmultiply(AWi,Ci2),WAc,True)
>>> cut = [(1900,2019,5)]
>>> ACAc = ACA.TQlinkCut(cut)
>>> len(ACAc._nodes)
6162
>>> len(ACAc._links)
17531
>>> for v in ACA.nodes(): ACA.setNode(v,'od',ACA.TQnetOutDeg(v))
>>> ACA._nodes[1][3]
{'mode': 1, 'lab': '#GRANOVET_M', 'act': [[1894, 2019, 1]], 'od': [(1894, 1973, 0), (1973, 1974, 16), (1974, 1985, 0), (1985, 1986, 7), (1986, 2005, 0), (2005, 2006, 19), (2006, 2009, 0), (2009, 2010, 19), (2010, 2019, 0)]}
>>> cut = [(1900,2019,15)]
>>> ACAd = ACA.TQnodeCut(cut,key='od')
>>> len(ACAd._nodes)
34235
>>> len(ACAd._links)
1675668
>>> len(ACA._links)
2352405
>>> ACAd._nodes[1][3]
{'mode': 1, 'lab': '#GRANOVET_M', 'act': [[1894, 2019, 1]], 'od': [(1973, 1974, 16), (2005, 2006, 19), (2009, 2010, 19)]}
>>> 
```
