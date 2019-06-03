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
C._info['time']['Tmin'] = 9; C._info['time']['Tmax'] = 87
C._info['Network'] = "AA"
C._info['title'] = "Twitter reactors and authors (gives a Like)"
C._info['meta'] = []
C.saveNetsJSON(file="AA.json",indent=2)
C = N.loadPajek(ddir+'/author.net')
C._info['time']['Tmin'] = 9; C._info['time']['Tmax'] = 87
C._info['Network'] = "PA"
C._info['title'] = "Twitter posts and authors"
C._info['meta'] = []
C.saveNetsJSON(file="PA.json",indent=2)
C = N.loadPajek(ddir+'/com.net')
C._info['time']['Tmin'] = 9; C._info['time']['Tmax'] = 87
C._info['Network'] = "PC"
C._info['title'] = "Twitter posts and comments"
C._info['meta'] = []
C.saveNetsJSON(file="PC.json",indent=2)
```
Some notes:
  * there is still some bug in `loadPajek` in determining Tmax and meta information; I inserted them manually
  * there were problems (Cyrillic strings) with the option  `ensure_ascii=False`  in  `json.dump`  in  `saveNetsJSON`. It works well with the option  `ensure_ascii=True`. In NetsJSON files the unicode characters are encoded in ASCII. The function  `loadNetsJSON` decodes them correctly.
```
>>> A = N.loadNetsJSON("AA.json")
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
 'Network': 'AA', 
 'title': 'Twitter reactors and authors (gives a Like)', 
 'meta': [{'date': 'Sat Jun  1 12:06:41 2019', 'title': 'saved from Graph to netsJSON'}], 
 'legends': {'Tlabs': {'1': '1'}}, 
 'required': {'nodes': ['id', 'mode', 'lab'], 'links': ['n1', 'n2', 'type']}, 
 'trace': [], 
 'time': (9, 87)}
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

PA = N.loadNetsJSON("PA.json")
namesPA = [ PA._nodes[e][3]['lab'] for e in PA._nodes ]
PC = N.loadNetsJSON("PC.json")
namesPC = [ PC._nodes[e][3]['lab'] for e in PC._nodes ]
AA = N.loadNetsJSON("AA.json")
namesAA = [ AA._nodes[e][3]['lab'] for e in AA._nodes ]
```

```
>>> PA = N.loadNetsJSON("PA.json")
>>> PA._info
{'simple': False, 'mode': 2, 'multirel': False, 'temporal': True, 'Network': 'PA', 
 'title': 'Twitter posts and authors', 
 'meta': [{'date': '2019', 'title': 'data collected', 'author': 'Aryuna Radnaeva', 
   'email': 'aryuna.radnaeva.95@gmail.com'},
  {'date': 'Sat Jun  1 14:32:59 2019', 'title': 'saved from Nets to netsJSON'}], 
 'legends': {'Tlabs': {
    '9': 'Oct-11', '10': 'Nov-11', '11': 'Dec-11', 
   '12': 'Jan-12', '13': 'Feb-12', '14': 'Mar-12', '15': 'Apr-12', '16': 'May-12', '17': 'Jun-12',
   '18': 'Jul-12', '19': 'Aug-12', '20': 'Sep-12', '21': 'Oct-12', '22': 'Nov-12', '23': 'Dec-12', 
   '24': 'Jan-13', '25': 'Feb-13', '26': 'Mar-13', '27': 'Apr-13', '28': 'May-13', '29': 'Jun-13',
   '30': 'Jul-13', '31': 'Aug-13', '32': 'Sep-13', '33': 'Oct-13', '34': 'Nov-13', '35': 'Dec-13', 
   '36': 'Jan-14', '37': 'Feb-14', '38': 'Mar-14', '39': 'Apr-14', '40': 'May-14', '41': 'Jun-14', 
   '42': 'Jul-14', '43': 'Aug-14', '44': 'Sep-14', '45': 'Oct-14', '46': 'Nov-14', '47': 'Dec-14', 
   '48': 'Jan-15', '49': 'Feb-15', '50': 'Mar-15', '51': 'Apr-15', '52': 'May-15', '53': 'Jun-15', 
   '54': 'Jul-15', '55': 'Aug-15', '56': 'Sep-15', '57': 'Oct-15', '58': 'Nov-15', '59': 'Dec-15',
   '60': 'Jan-16', '61': 'Feb-16', '62': 'Mar-16', '63': 'Apr-16', '64': 'May-16', '65': 'Jun-16',
   '66': 'Jul-16', '67': 'Aug-16', '68': 'Sep-16', '69': 'Oct-16', '70': 'Nov-16', '71': 'Dec-16', 
   '72': 'Jan-17', '73': 'Feb-17', '74': 'Mar-17', '75': 'Apr-17', '76': 'May-17', '77': 'Jun-17', 
   '78': 'Jul-17', '79': 'Aug-17', '80': 'Sep-17', '81': 'Oct-17', '82': 'Nov-17', '83': 'Dec-17', 
   '84': 'Jan-18', '85': 'Feb-18', '86': 'Mar-18', '87': 'Apr-18'}}, 
 'required': {'nodes': ['id', 'mode', 'lab'], 'links': ['n1', 'n2', 'type']}, 
 'dim': [34305, 818], 'directed': True, 'trace': [], 'time': (9, 87)}
>>> 
```