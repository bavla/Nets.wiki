# Nets

 Network analysis package
by Batagelj, V.: 12. September 2010  Graph, later renamed to Net. 12. August 2017 renamed to Nets

Libraries re, sys, os, json, TQ, datetime, platform
 turtle, webbrowser, math, random,  itertools, warnings, copy, collections 

## Basic constructors

    def initNode(self,e): return self._links[e][0]

    def termNode(self,e): return self._links[e][1]

    def twin(self,u,e): twin node of a link e with the endnode u

    def __init__(self,simple=False,mode=1,multirel=False,temporal=False,network="test",title="Test",):  creates an empty network

    def __str__(self): converts the network into a string representation (don't use for larger networks)

    __repr__ = __str__

    def __len__(self): return len(self._nodes)  len G = number of nodes

    def nodes(self):  list of nodes (as iterator)

    def nodesMode(self,mode):  list of nodes of selected mode (as iterator)

    def links(self):  list of links (as iterator)

    def edges(self):   list of edges (as iterator)

    def arcs(self):   list of arcs (as iterator)

    def link(self,e): return self._links[e]  description of link e

    def Info(self):  print basic properties of the network

    def addNode(self,u,mode=1):  add new node to the network (of selected mode)

    def addEdge(self,u,v,w={},rel=None,lid=None):  add new edge to the network; returns link's id

    def addArc(self,u,v,w={},rel=None,lid=None):  add new arc to the network; returns link's id

    def delLink(self,e): delete link e	

    def delNode(self,u): delete node u

    def delLoops(self):  delete all loops in the network

    def setInfo(self,key,val): self._info[key] = val  

    def getInfo(self,key): return self._info[key]

    def setNode(self,u,key,val):   set the node property key to value val

    def setNodes(self,key,val):   set the node property key to value val for all nodes
        
    def getNode(self,u,key,null=None):  get the value of the node property ; if missing return the null value

    def delProp(self,key):  remove node property key from the network

    def indEdge(self,uv):   return id of the edge uv = (u,v)
    
    def indArc(self,uv):    return id of the arc uv = (u,v)
    	
    def setLink(self,e,key,val):   set the weight key of the link e to value val

    def getLink(self,e,key,null=None):   get the value of the weight key of the link e ; if missing return the null value
        
    def delWeight(self,key):  link weight key from the network
    	
    def setLoops(self,key='tq',val=TQ.TQ.sN):  set all weights key on loops to the value val



## Neighbors and stars

    def neighbors(self,u): set of neighbors of the node u 
        
    def edgeNeighbors(self,u):  set of edge neighbors of the node u 
        
    def inArcNeighbors(self,u):  set of inarc neighbors of the node u 
        
    def outArcNeighbors(self,u): set of outarc neighbors of the node u 
        
    def inNeighbors(self,u):  set of in-neighbors of the node u 
        
    def outNeighbors(self,u):  set of out-neighbors of the node u 
        
    def edgeStar(self,u): list of edges in node u (as iterator)
        
    def inArcStar(self,u): list of incoming arcs in node u (as iterator)
        
    def outArcStar(self,u):  list of outgoing arcs in node u (as iterator)
        
    def star(self,u): list of all links in node u (as iterator)
        
    def inStar(self,u): list of all incoming links in node u (as iterator)
        
    def outStar(self,u):  list of all outgoing links in node u (as iterator)
        
    def __iter__(self): for v in self._nodes.keys(): yield v

## Mixed

    def degree(self,u):  degree of node  u

    def inDegree(self,u): indegree of node u

    def outDegree(self,u): outdegree of node  u

    def pairs2edges(self):  convert symmetric directed network into the corresponding undirected network

    def topLinks(self,key='w',thresh=0,NA=0):  returns list of top values of the weight key larger or equal to thresh; missing weights get value NA
        
    def reverse(self):  transpose one-mode network (internal fast procedure)
       
    def transpose(self): transpose the network - reverse the direction of arcs

    def one2twoMode(self):  transform one-mode into two-mode network (both sets equal)

## Multiplication

    def two2oneEq(self,noDup=True):   
    # check - probably needs rewriting

    def two2oneRows(self,key='w'):  two-mode projection to the first set (Rows)

    def two2oneCols(self, key='w'):  two-mode projection to the second set (Cols)

    def multiply(A,B,key='w',oneMode=False): product of compatible two-mode networks for weight key

## Network visualization

    def TQshow(tq,cdir,TQmax,Tmin,Tmax,w,h,tit, fill='steelblue',xLab=70,yLab=40):  display TQ
         b = webbrowser.get('windows-default')
    #   b.open('c:/users/batagelj/work/python/graph/chart/barChart.html')
        b.open(cdir+'/TQchart.html')

    def getXY(self,u):  get coordinates; if missing they are randomly generated

    def drawNode(self,u,rr=10,cols=('white','black')):  display node

    def drawLink(self,u,v,w=1,col='blue',arc=False): display link

    def draw(self,W,H,bg,col='col',d=15,colors=Colors): draw network

    def onCircle(self,p=None):  coordinates on circle

    def ErdosRenyiGraph(n,m):  random ER graph with n nodes and m links


## TQ

    def TQnormal(self,key='tq'):  return normalized temporal network

    def TQnodeCut(self,cut,key='act'):  node cut of the temporal network for property key for TQ cut

    def TQlinkCut(self,cut,key='tq'):  link cut of the temporal network for weight key for TQ cut

    def TQtopLoops(self,key='tq',thresh=0):  list of top loop TQ weights key with the total value at least thresh

    def TQtopLinks(self,key='tq',thresh=0):   list of top link TQ weights key with the total value at least thresh
    
    def TQtwo2oneRows(self,lType='edge',key='tq'):  two-mode temporal network row (first set) projection for weight key

    def TQtwo2oneCols(self,lType='edge',key='tq'):  two-mode temporal network column (second set) projection for weight key

    def TQtwo2oneNorm(self,nType='normal',key='tq'): two-mode temporal network row (first set) normalized projection for weight key
     nType in { 'normal', 'Newman' }

    def TQmultiply(A,B,oneMode=False,keyA='tq',keyB='tq'): return product of two-mode temporal networks

    def TQactivity(self,Rows,Cols):  activity between sets of nodes Rows and Cols !!! ad parameter key

    def TQnetDeg(self,u,key='tq'):  temporal degree of node u for weight key

    def TQnetInDeg(self,u,key='tq'):   temporal indegree of node u for weight key

    def TQnetOutDeg(self,u,key='tq'):  temporal outdegree of node u for weight key

    def TQnetSum(self,u,key='tq'):  temporal sum of node u for weight key

    def TQnetInSum(self,u,key='tq'):   temporal insum of node u for weight key

    def TQnetOutSum(self,u,key='tq'):   temporal outsum of node u for weight key
    
    def TQnetBin(self,key='tq'): binarize TQ weights key in the network
        
    def TQgraph2mat(self):  convert the temporal network to its matrix for weight  !!! add a parameter key

    def Index(self): return { v[3]['lab']: k for k,v in self._nodes.items() }

    def TQgetLinkValue(self,i,lu,lv): return self._links[(i[lu],i[lv])][4]['tq']


## Input / Output

    def loadPajek(file):   load Pajek file into network; return network
    # problems with names containing [ or ]
    # in case of problem with an UTF-8 file add a comment as the first line
    # see: https://github.com/bavla/SocNet/wiki/NumAuthors

    def loadNetsJSON(file, encoding='utf-8'):  load and return network described in NetsJSON

    def savePajek(self,file,key='w',coord=True):  save network as Pajek file for weight key
    # sprogramiraj še za dvodelna omrežja

    def oneMode2netsJSON(yFile,netFile,jsonFile,instant=True,key='w',replace=True,indent=None):
    convert Pajek's year partition and one-mode network in temporal network in NetsJSON

    def twoMode2netsJSON(yFile,netFile,jsonFile,instant=True,key='w', replace=True,indent=None):
    convert Pajek's year partition and two-mode network in temporal network in NetsJSON
    replace=True - remove links with weight key, they are replaced by tq  !!! add parameter tq

    def loadPajekClu(self,key,file):  load Pajek's partition as property  key

    def savePajekClu(self,key,file):  save property key as Pajek's partition

    def loadPajekVec(self,key,file):  load Pajek's vector as property  key

    def savePajekVec(self,key,file):  save property key as Pajek's vector


## Static methods


    def location():  return [platform.uname()[1], os.getcwd()]

    def turtleXY(T): return ((T[0]-0.5)*t.window_width(),(T[1]-0.5)*t.window_height())

    def extractTQ(s):  converts string  s  into  TQ

```
 
class Network(Search,Coloring):
    class NetworkError(RuntimeError): pass

    Colors = ['White','Black','Red','Blue','Green','Magenta','Cyan',
        'Yellow', 'Brown', 'Orange', 'Lime', 'Pink', 'Purple', 'Orchid',
        'Salmon', 'SeaGreen']
    INFTY = float('inf')
    

    def seqColoring(self,key='col'):
        fresh = 0; pal = set(range(1,20))
        for v in self.nodes(): self.setNode(v,key,fresh)
        p=list(self._nodes.keys()); shuffle(p)
        used = set()
        for v in p:
            free = used - \
                {self.getNode(u,key) for u in self.neighbors(v)}
            if len(free)==0:
                col = pal.pop()
                if len(pal) == 0: pal.add(col+1)
                free.add(col); used.add(col)
            self.setNode(v,key,free.pop())
        return len(used)

    def acyImportance(self,alpha,key='aImp'):
#   CDG, Paris, 21.10.2012
        for v in self.nodes():
            self.setNode(v,'outD',self.outDegree(v))
        for v in self.topologicalOrder():
            s = 1
            for u in self.inNeighbors(v):
                s = s + alpha*self.getNode(u,key)/self.getNode(u,'outD')
            self.setNode(v,key,s)

    def acyProbFlow(self,key='aPflow'):
#   Jena-Frankfurt, 5.7.2013
#   ~ acyImportance; alpha=1, standardized wo feed-back
        nInit = 0
        for v in self.nodes():
            self.setNode(v,'outD',self.outDegree(v))
            if self.inDegree(v)==0: nInit += 1
        for v in self.topologicalOrder():
            s = 0
            for u in self.inNeighbors(v):
                s = s + self.getNode(u,key)/self.getNode(u,'outD')
            if s==0: s = 1/nInit
            self.setNode(v,key,s)

# Transitive skeleton
# Piran, 26.12.2013
    def existsPath(self,K,u,h):
        F = set()
        for t in K:
            N = self.outArcNeighbors(t)
            if u in N: return True
            F = F | set({z for z in N if h[z-1] < h[u-1]})
        if len(F)==0: return False
        return self.existsPath(F,u,h)

    def tSkelet(self):
        print('Transitive skeleton')
        self.depth(); h = [0]*len(self)
        for i in range(len(self)): h[i] = self.getNode(i+1,'depth')
        p = [v+1 for (v,h) in sorted(list(enumerate(h)), key=lambda q: q[1])]
        p.reverse(); S = deepcopy(self)
        for v in p:
            for u in S.outArcNeighbors(v):
                if (h[u-1]-h[v-1])==1:
                    # print("accept",v,u)
                    continue
                T = set(S.outArcNeighbors(v)) - {u}
                K = {t for t in T if h[t-1]<h[u-1]}
                if len(K)==0: continue
                if S.existsPath(K,u,h):
                    S.delArc(v,u) #; print('delete',v,u)
        return S

    def cSkelet(self):
        print('Transitive skeleton count')
        self.depth(); hMax = 0
        for i in range(len(self)): hMax = max(hMax,self.getNode(i+1,'depth'))
        print('max depth = ',hMax)
        h = [0]*(hMax+1)
        for (u,v,k) in self.links():
           d = self.getNode(v,'depth') - self.getNode(u,'depth')
           h[d] += 1
        return h

# adapted from Rodion Efremov's
# Breadth-first search: traditional and bidirectional in Python
# https://codereview.stackexchange.com/questions/111208/breadth-first-search-traditional-and-bidirectional-in-python
# by Vladimir Batagelj, June 12, 2020

    def traceback_path(target, parents):
        path = []; current = target
        while current:
            path.append(current)
            current = parents[current]
        return list(reversed(path))
    def bi_traceback_path(touch_node, parents_a, parents_b):
        path = []; current = touch_node
        while current:
            path.append(current)
            current = parents_a[current]
        path = list(reversed(path))
        current = parents_b[touch_node]
        while current:
            path.append(current)
            current = parents_b[current]
        return path
    def BFSpair(self, source, target):
        queue = deque([source])
        parents = {source: None}
        while len(queue) > 0:
            current = queue.popleft()
            if current is target:
                return Network.traceback_path(target, parents)
            for child in self.outNeighbors(current):
                if child not in parents.keys():
                    parents[child] = current
                    queue.append(child)
        return []
    def biBFSpair(self, source, target):
        queue_a = deque([source]); queue_b = deque([target])
        parents_a = {source: None}; parents_b = {target: None}
        distance_a = {source: 0}; distance_b = {target: 0}
        best_cost = Network.INFTY; touch_node = None
        while len(queue_a) > 0 and len(queue_b) > 0:
            dist_a = distance_a[queue_a[0]]
            dist_b = distance_b[queue_b[0]]
            if touch_node and best_cost < dist_a + dist_b:
                return Network.bi_traceback_path(touch_node, parents_a, parents_b)
            # Trivial load balancing
            if dist_a < dist_b:
                current = queue_a.popleft()
                if current in distance_b.keys() and best_cost > dist_a + dist_b:
                    best_cost = dist_a + dist_b
                    touch_node = current
                for child in self.outNeighbors(current):
                    if child not in distance_a.keys():
                        distance_a[child] = distance_a[current] + 1
                        parents_a[child] = current
                        queue_a.append(child)
            else:
                current = queue_b.popleft()
                if current in distance_a.keys() and best_cost > dist_a + dist_b:
                    best_cost = dist_a + dist_b
                    touch_node = current
                for parent in self.inNeighbors(current):
                    if parent not in distance_b.keys():
                        distance_b[parent] = distance_b[current] + 1
                        parents_b[parent] = current
                        queue_b.append(parent)
        return []

# Python program to find biconnected components in a given undirected graph
# using algorithm by John Hopcroft and Robert Tarjan.
# https://www.geeksforgeeks.org/biconnected-components/
# Complexity : O(V+E)
# adapted for Nets by Vladimir Batagelj, June 21, 2020

# A recursive function that finds biconnected
# components using DFS traversal
# u - The vertex to be visited next
# disc[] - Stores discovery times of visited vertices
# low[] - Earliest visited vertex (the vertex with minimum
# discovery time) that can be reached from subtree
# rooted with current vertex
# st - Stack to store visited edges'''
    def BCCUtil(self, u, key): 
        global parent, low, disc, st, Time, count 
        children =0;
        Time += 1; disc[u] = Time; low[u] = Time 
        for v in self.edgeNeighbors(u):
            if disc[v] == -1 :
                parent[v] = u; children += 1
                e = (min(u,v),max(u,v)); st.append(e) 
                self.BCCUtil(v,key)
                low[u] = min(low[u], low[v]) 
                if (disc[u] == 1 and children > 1) or \
                   (disc[u] > 1 and low[v] >= disc[u]):
                    count +=1; w = -1
                    while w != e:
                        w = st.pop() # ; print(w,)
                        self.setLink(self.indEdge(w),key,count)
                    # print("")
            elif v != parent[u]:
                low[u] = min(low[u],disc[v])
                if disc[v] < disc[u]: st.append((min(u,v),max(u,v)))
 
#The function to do DFS traversal. It uses recursive BCCUtil()
    def BCC(self,key='BiCo'):
        global parent, low, disc, st, Time, count
        n = len(self._nodes); Time = 0; count = 0 
        disc = [-1] * (n+1); low = [-1] * (n+1)
        parent = [-1] * (n+1); st = []
        for i in self.nodes():
            if disc[i] == -1: self.BCCUtil(i,key) 
            if st:
                count +=1 
                while st:
                    w = st.pop()  # ; print(w,)
                    self.setLink(self.indEdge(w),key,count)
                # print("")
        self._info[key] = count
# shortest cycle weights
    def shortCyWeight(self,key='scy'):
    # biconnected components decomposition
        n = len(self._nodes); infinity = float('inf')
        self.BCC()
        count = self.getInfo('BiCo')
        for e in self._links: self.setLink(e,key,infinity)
        BiCo = [ self.getLink(e,'BiCo') for e in self.links()]
        size = [0] * (count+1)
        for c in BiCo: size[c] += 1
        for e in self.links():
            if size[self.getLink(e,'BiCo')] == 1: self.setLink(e,key,n+1)
    # triangles
        for e in self._links:
            if self.getLink(e,key) == infinity:
                u = self._links[e][0]; v = self._links[e][1]
                if len(self._nodes[u][0]) > len(self._nodes[v][0]): u,v = v,u
                found = False
                for t in self._nodes[u][0]:
                    if t in self._nodes[v][0]:
                        found = True
                        self.setLink(self.indEdge((u,t)),key,3)
                        self.setLink(self.indEdge((v,t)),key,3)
                    if found: self.setLink(self.indEdge((u,v)),key,3)
    # shortest cycles for remaining edges
        L = self._links.keys()
        for e in L:
            c = self.getLink(e,key)
            if c==infinity or (3 < c and c < (n+1)):
                u,v,d,r,w = self.link(e)
                self.delLink(e)
                S = self.biBFSpair(u,v)
                w[key] = n+1 if len(S) == 0 else len(S)
                self.addEdge(u,v,w)

# if __name__ == '__main__':


```
