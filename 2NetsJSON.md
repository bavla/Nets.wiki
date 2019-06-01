# Converting to NetsJSON

[twitterNet.zip](https://github.com/bavla/Nets/tree/master/data/twitter/), [twitterJSON.zip](https://github.com/bavla/Nets/tree/master/data/twitter/)
## Conversion
To convert Pajek's temporal network files into NetsJSON format I used the following code
```
gdir = "c:/users/batagelj/work/python/graph/Nets"
wdir = "C:/Users/batagelj/work/R/pajek/twitter"
ddir = "C:/Users/batagelj/work/R/pajek/twitter/temporal"
cdir = "C:/Users/batagelj/work/R/pajek/twitter/chart"
import sys, os, re, datetime, json
sys.path = [gdir]+sys.path; os.chdir(wdir)
from TQ import *
from Nets import Network as N
C = N.loadPajek(ddir+'/act2.net')
C._info['time']['Tmax'] = 87
C._info['Network'] = "act2"
C._info['title'] = "Aryuna act2"
C._info['meta'] = []
C.saveNetsJSON(file="act2.json",indent=2)
C = N.loadPajek(ddir+'/author.net')
C._info['time']['Tmax'] = 87
C._info['Network'] = "author"
C._info['title'] = "Aryuna author"
C._info['meta'] = []
C.saveNetsJSON(file="author.json",indent=2)
C = N.loadPajek(ddir+'/com.net')
C._info['time']['Tmax'] = 87
C._info['Network'] = "com"
C._info['title'] = "Aryuna com"
C._info['meta'] = []
C.saveNetsJSON(file="com.json",indent=2)
```
Some notes:
  * there is still some bug in `loadPajek` in determining Tmax and meta information; I inserted them manually
  * there were problems (Cyrillic strings) with the option  `ensure_ascii=False`  in  `json.dump`  in  `saveNetsJSON`. It works well with the option  `ensure_ascii=True`. In NetsJSON files the unicode characters are encoded in ASCII. The function  `loadNetsJSON` decodes them correctly.
```
>>> A = N.loadNetsJSON("act2.json")
>>> names = [ A._nodes[e][3]['lab'] for e in A._nodes ]
>>> names[1:10]
['Дмитрий Фролов', 'Любовь Бронзино', 'Yulia Kormushina', 'Alexandra Timokhovich', 
'Natalie Basova', 'Nastya Indrikova', 'Mila Novichenkova', 'Вероника Бизюкова', 
'Olga  Olisova']
```
  * the  _info  of a network needs some manual editing
```
>>> A._info
{'simple': False, 
 'mode': 1, 
 'directed': True, 
 'multirel': False, 
 'temporal': True, 
 'Network': 'act2', 
 'title': 'Aryuna act2', 
 'meta': [{'date': 'Sat Jun  1 12:06:41 2019', 'title': 'saved from Graph to netsJSON'}], 
 'legends': {'Tlabs': {'1': '1'}}, 
 'required': {'nodes': ['id', 'mode', 'lab'], 'links': ['n1', 'n2', 'type']}, 
 'trace': [], 
 'time': (1, 87)}
```


## Loading NetsJSON files
```
gdir = "c:/users/batagelj/work/python/graph/Nets"
wdir = "C:/Users/batagelj/work/R/pajek/twitter"
ddir = "C:/Users/batagelj/work/R/pajek/twitter/temporal"
cdir = "C:/Users/batagelj/work/R/pajek/twitter/chart"
import sys, os, re, datetime, json
sys.path = [gdir]+sys.path; os.chdir(wdir)
from TQ import *
from Nets import Network as N

Au = N.loadNetsJSON("author.json")
namesAu = [ Au._nodes[e][3]['lab'] for e in Au._nodes ]
C = N.loadNetsJSON("author.json")
namesC = [ C._nodes[e][3]['lab'] for e in C._nodes ]
A = N.loadNetsJSON("act2.json")
namesA = [ A._nodes[e][3]['lab'] for e in A._nodes ]
```

