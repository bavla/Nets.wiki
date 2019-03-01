# Temporal Bibliographic Networks

```
\subsection{Converting Pajek net and clu files into temporal network in netsJSON}

To set up an environment for computing our examples we have to put in the directory \texttt{gdir} Python files (\texttt{Nets.py}, \texttt{TQ.py}, \texttt{search.py}, \texttt{coloring.py}, \texttt{IndexMinPQ.py}) from the library Nets, and in the subdirectory \texttt{cdir} the files  \texttt{TQchart.html}, \texttt{d3.v3.min.js} and \texttt{barData.js}.  The directory \texttt{ndir} contains the network data and  the directory \texttt{wdir} contains the results.
% gdir = 'c:/users/batagelj/work/python/graph/Nets'
% wdir = 'c:/users/batagelj/work/python/graph/Nets/peere'
% ndir = 'c:/users/batagelj/work/python/WoS/peere2'
% cdir = 'c:/users/batagelj/work/python/graph/chart'
{
\footnotesize
\renewcommand{\baselinestretch}{0.8}
\begin{verbatim}
gdir = 'c:/path/Nets'
wdir = 'c:/path/Test/peere'
ndir = 'c:/path/WoS/peere2'
cdir = 'c:/path/Nets/chart'
import sys, os, datetime, json
sys.path = [gdir]+sys.path; os.chdir(wdir)
from TQ import *
from Nets import Network as N
net = ndir+"/WAd.net"
clu = ndir+"/Yeard.clu"
t1 = datetime.datetime.now(); print("started: ",t1.ctime(),"\n")
WAc = N.twoMode2netsJSON(clu,net,'WAcum.json',instant=False)
t2 = datetime.datetime.now() 
print("\nconverted to cumulative TN: ",t2.ctime(),"\ntime used: ", t2-t1)
WAi = N.twoMode2netsJSON(clu,net,'WAins.json',instant=True)
t3 = datetime.datetime.now() 
print("\nconverted to instantaneous TN: ",t3.ctime(),"\ntime used: ", t3-t2)
cit = ndir+"/CiteD.net"
Citei = N.oneMode2netsJSON(clu,cit,'CiteIns.json',instant=True)
t4 = datetime.datetime.now()
print("\nconverted to instantaneous TN: ",t4.ctime(),"\ntime used: ", t4-t3)
ia = WAi.Index()
ic = Citei.Index()
\end{verbatim}
}
\normalsize


\subsection{Productivities of authors}

{
\footnotesize
\renewcommand{\baselinestretch}{0.8}
\begin{verbatim}
>>> tit = 'BORNMANN_L';  b = ia[tit]
>>> pr = WAi.TQnetInSum(b)
>>> pr
[(2005, 2006, 4), (2006, 2007, 3), (2007, 2008, 4), (2008, 2009, 9),...
>>> TQ.TqSummary(pr)
(1900, 2017, 0, 14)
>>> TQmax = 15; Tmin = 1995; Tmax = 2016; w = 600; h = 150
>>> N.TQshow(pr,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')
>>> cpr = WAc.TQnetInSum(b)
>>> cpr
[(2005, 2006, 4), (2006, 2007, 7), (2007, 2008, 11), (2008, 2009, 20),...
>>> TQmax = 65; Tmin = 1995; Tmax = 2016; w = 600; h = 250
>>> N.TQshow(cpr,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')
>>> WAni = WAi.TQnormal()
>>> fpr = WAni.TQnetInSum(b)
>>> fpr
[(2006, 2007, 1.3333333333333333), (2007, 2008, 1.6666666666666665),...
>>> TQmax = 7; Tmin = 1995; Tmax = 2016; w = 600; h = 150
>>> N.TQshow(fpr,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')
\end{verbatim}
}
\normalsize

\subsection{Citations between works}

{
\footnotesize
\renewcommand{\baselinestretch}{0.8}
\begin{verbatim}
>>> tit = 'PETERS_D(1982)5:187'; c = ic[tit]
>>> ci = Citei.TQnetInSum(c)
>>> ci
[(1982, 1983, 1), (1983, 1984, 4), (1984, 1986, 3), (1986, 1987, 2), ...
>>> TQmax = 15; Tmin = 1980; Tmax = 2016; w = 600; h = 150
>>> N.TQshow(ci,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='blue')
>>> tit = 'HIRSCH_J(2005)102:16569'; c = ic[tit]
>>> ci = Citei.TQnetInSum(c)
>>> ci
[(2005, 2006, 0), (2006, 2007, 3), (2007, 2008, 4), (2008, 2009, 7), ...
>>> TQmax = 25; Tmin = 2000; Tmax = 2017; w = 600; h = 250
>>> N.TQshow(ci,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='blue')
\end{verbatim}
}
\normalsize

\subsection{Temporal coauthorship network}

{
\footnotesize
\renewcommand{\baselinestretch}{0.8}
\begin{verbatim}
>>> Co = WAi.TQtwo2oneCols()
>>> Co.saveNetsJSON('CoIns.json',indent=2)
>>> Co.delLoops()
>>> C = Co.TQtopLinks(thresh=15)
>>> tit = C[0][2]+' - '+C[0][3]; bd = C[0][5]
>>> TQmax = 15; Tmin = 2000; Tmax = 2017; w = 600; h = 150
>>> N.TQshow(bd,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')
>>> tit = C[2][2]+' - '+C[2][3]; ra = C[2][5]
>>> TQmax = 10; Tmin = 1996; Tmax = 2017; w = 600; h = 150
>>> N.TQshow(ra,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')
>>> TQ.total(bd), TQ.total(ra)
(42, 17)
\end{verbatim}
}
\normalsize

\subsection{Citations between journals}

{
\footnotesize
\renewcommand{\baselinestretch}{0.8}
\begin{verbatim}
>>> jrn = ndir+"/WJd.net"
>>> WJc = N.twoMode2netJSON(clu,jrn,'WJcum.json',instant=False)
>>> WJi = N.twoMode2netJSON(clu,jrn,'WJins.json',instant=True)
>>> JCJ = N.TQmultiply(N.TQmultiply(WJi.transpose(),Citei.one2twoMode()),WJc,True)
>>> L = JCJ.TQtopLoops(thresh=100)
>>> tit = L[0][1]; jm = L[0][3]
>>> TQmax = 70; Tmin = 1970; Tmax = 2017; w = 600; h = 200
>>> N.TQshow(jm,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='blue')
>>> tit = L[1][1]; sm = L[1][3]
>>> TQmax = 35; Tmin = 1990; Tmax = 2017; w = 600; h = 200
>>> N.TQshow(sm,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='blue')
>>> JCJ.delLoops()
>>> T = JCJ.TQtopLinks(thresh=70)
>>> tit = T[2][2]+' - '+T[2][3]; bj = T[2][5]
>>> TQmax = 25; Tmin = 1990; Tmax = 2017; w = 600; h = 200
>>> N.TQshow(bj,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')
>>> tit = T[3][2]+' - '+T[3][3]; pj = T[3][5]
>>> TQmax = 25; Tmin = 2005; Tmax = 2017; w = 600; h = 200
>>> N.TQshow(pj,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')
>>> jci = TQ.cutGE(JCJ.TQnetInSum(T[2][1]),1e-10)
>>> TQ.TqSummary(jci)
(1979, 2017, 1, 276)
>>> TQ.total(jci)
3861
>>> tit = '*others* - '+T[2][3]
>>> TQmax = 280; Tmin = 1975; Tmax = 2017; w = 600; h = 200
>>> N.TQshow(jci,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')
\end{verbatim}
}
\normalsize

```
