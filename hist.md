# Temporal quantities as histograms

**siHist(H,first,last,instant=TRUE,lab=NULL,PDF=FALSE,w=6,h=4.2,ylim=NULL,**\
**col="blue",cex.axis=0.7,cex.names=0.7,xpd=FALSE,xlab=0,ylab=NULL,cex.lab=0.8,...)**

**biHist(H,first,last,lab=NULL,PDF=FALSE,w=6,h=4.2,ylim=NULL,**\
**col=c("steelblue","khaki2"),cex.axis=0.7,cex.names=0.7,xpd=FALSE,**\
**xlab=0,ylab=NULL,cex.lab=0.8,...)**

**coHist(H1,H2,first,last,lab=NULL,PDF=FALSE,w=6,h=4.2,ylim=NULL,**\
**col=c("purple4","royalblue1","tomato1"),cex.axis=0.7,cex.names=0.7,xpd=FALSE,**\
**xlab=0,ylab=NULL,cex.lab=0.8,...)**

**triHist(H1,H2,H3,first,last,lab=NULL,PDF=FALSE,w=6,h=4.2,**\
**ylim=NULL,col=c("purple4","royalblue1","tomato1"),cex.axis=0.7,**\
**cex.names=0.7,xpd=FALSE,xlab=0,ylab=NULL,cex.lab=0.8,...)**

Functions **siHist**, **biHist**, and **coHist** draw temporal quantities (TQs) in the by year time scale as histograms on the screen or to a PDF file. They are based on the function **barplot**. A temporal quantity is given in parameter **H** in the format list(author_name,array[intervals,c(f,s,v)]). Parameters **first** and **last** set the range of years first:last to be displayed.

  * **siHist** - displays a single instantaneous TQ if  **instant=TRUE**, otherwise it displays its cumulative version.\
[[https://github.com/bavla/SocNet/raw/master/pics/siDunbar.png]]
  * **biHist** - displays a single instantaneous TQ and its cumulative version as a background.\
[[https://github.com/bavla/SocNet/raw/master/pics/biValente.png]]
  * **coHist** - displays a pair of overlapping TQs.\
[[https://github.com/bavla/SocNet/raw/master/pics/coDunVal.png]]
  * **triHist** - displays three TQs, TQ1 <= TQ2 <= TQ3.\
[[https://github.com/bavla/SocNet/raw/master/pics/Granovetter_ACiA.png]]

Common parameters:

  * **lab** - author's name; if NULL the name from H is used.
  * **xlab**, **ylab** - position of the label; default: left upper corner.
  * **cex.lab** - size of the label.
  * **PDF** - **PDF=FALSE** - display on the screen; **PDF=TRUE** - save to PDF file author_name.PDF; **PDF=**name - save to the file name.PDF. 
  * **w, h** - width **w** and hight **h** of the PDF page.
  * **ylim** - range of values to be displayed.
  * **col** - color(s) of histogram(s).
  * **cex.axis** - size of values on y-axis.
  * **cex.names** - size of year labels.
  * **xpd** - should bars be allowed to go outside region?

If the parameter **lab** contains problematic characters (such as \n or : ) set the parameter **PDF** explicitly.

**byYear(TQ,i,ymin,ymax)**

The function **byYear** is an auxiliary function that transforms a TQ into a vector of values of TQ for the years in the interval ymin:ymax.

## Examples
```
> wdir <- "C:/Users/batagelj/test/socnet/test/"
> setwd(wdir)
> library(jsonlite)
> JSON <- "https://raw.githubusercontent.com/bavla/Nets/master/data/time/TQs.json"
> TQs <- fromJSON(JSON,flatten=TRUE)
> source("https://raw.githubusercontent.com/bavla/Nets/master/source/hist.R")
> 
> siHist(TQs[[4]],1990,2018,ylim=c(0,14))
> biHist(TQs[[3]],1990,2018,lab="Tom Valente",cex.lab=1.2,ylim=c(0,100))
> N <- c("Mark Newman","Carl Latkin","Thomas Valente","Robin Dunbar")
> for(i in 1:4) siHist(TQs[[i]],1990,2018,lab=N[i],cex.lab=1.2,PDF=TRUE)
> DV <- paste(N[4],"\n",N[3],sep="")
> coHist(TQs[[4]],TQs[[3]],1990,2018,lab=DV,cex.lab=1.5,ylab=10)
> coHist(TQs[[4]],TQs[[3]],1990,2018,lab=DV,cex.lab=1.5,ylab=10,PDF="DuVa.pdf")
```

[[Additional info|https://github.com/bavla/SocNet/wiki/CombHist]]


