# Temporal quantities as histograms

**siHist(H,first,last,instant=TRUE,lab=NULL,PDF=FALSE,w=6,h=4.2,ylim=NULL,**\\
**col="blue",cex.axis=0.7,cex.names=0.7,xpd=FALSE,xlab=0,ylab=NULL,cex.lab=0.8,...)**

**biHist(H,first,last,lab=NULL,PDF=FALSE,w=6,h=4.2,ylim=NULL,**\\
**col=c("steelblue","khaki2"),cex.axis=0.7,cex.names=0.7,xpd=FALSE,**\\
**xlab=0,ylab=NULL,cex.lab=0.8,...)**

**coHist(H1,H2,first,last,lab=NULL,PDF=FALSE,w=6,h=4.2,ylim=NULL,**\\
**col=c("purple4","royalblue1","tomato1"),cex.axis=0.7,cex.names=0.7,xpd=FALSE,**\\
**xlab=0,ylab=NULL,cex.lab=0.8,...)**

Functions **siHist**, **biHist**, and **coHist** draw temporal quantities (TQs) in the by year time scale as histograms on the screen or to a PDF file. A temporal quantity is given in parameter **H** in the format list(author_name,array[intervals,c(f,s,v)]). Parameters **first** and **last** set the range of years first:last to be displayed.

  * **siHist** - displays a single instantaneous TQ if  **instant=TRUE**, otherwise it displays its cumulative version.
  * **biHist** - displays a single instantaneous TQ and its cumulative version as a background.
  * **coHist** - displays a pair of overlapping TQs.

Common parameters:

  * **lab** - author's name; if NULL the name from H is used.
  * **xlab**, **ylab** - position of the label; default: left upper corner.
  * **cex.lab** - size of the label.
  * **PDF** - **PDF=FALSE** - display on the screen; **PDF=TRUE** - save to PDF file author_name.PDF; **PDF=**name - save to the file name.PDF.

**byYear(TQ,i,ymin,ymax)**

The function **byYear** is an auxiliary function that transforms a TQ into a vector of values of TQ for the years in the interval ymin:ymax.

```
```

```
biHist <- function(H,first,last,lab=NULL,PDF=FALSE,w=6,h=4.2,
  ylim=NULL,col=c("steelblue","khaki2"),cex.axis=0.7,cex.names=0.7,
  xpd=FALSE,xlab=0,ylab=NULL,cex.lab=0.8,...){
  author <- H[[1]]; TQ <- H[[2]]; i <- 1
  while(TQ[i,3]<=0) i <- i+1
  ymin <- min(first,TQ[i,1]); ymax <- max(last,TQ[nrow(TQ),2])   
  years <- ymin:ymax 
  value <- byYear(TQ,i,ymin,ymax)
  range <- first:last; names <- as.character(range)
  fs <- cumsum(value); fr <- fs-value;
  for(j in 1:length(years)) if(years[j]==first) break
  index <- j:(j+length(range)-1)  
  D <- rbind(value[index],fr[index])
  if(is.null(lab)) lab <- author
  if(is.character(PDF)) {Pdf <- PDF; PDF <- TRUE} else {
    if(PDF) Pdf <- paste("bi",author,".pdf",sep="") }
  if(PDF) pdf(Pdf,width=w,height=h)
  par(mar=c(6,4,4,4))
  barplot(height=D, col=col, names.arg=names, las=2, 
    cex.axis=cex.axis, cex.names=cex.names, space=0, border = NA,
    ylim=ylim, xpd=xpd, ... )
  if(is.null(ylab)) ylab <- 0.9*if(is.null(ylim)) 
    fs[index[length(index)]] else ylim[2] 
  text(xlab,ylab,lab,pos=4,cex=cex.lab, ...)
  if(PDF) dev.off() 
}
```

```
siHist <- function(H,first,last,instant=TRUE,lab=NULL,PDF=FALSE,
  w=6,h=4.2,col="blue",cex.axis=0.7,cex.names=0.7,ylim=NULL,
  xpd=FALSE,xlab=0,ylab=NULL,cex.lab=0.8,...){
  author <- H[[1]]; TQ <- H[[2]]; i <- 1
  while(TQ[i,3]<=0) i <- i+1
  ymin <- min(first,TQ[i,1]); ymax <- max(last,TQ[nrow(TQ),2])   
  years <- ymin:ymax 
  value <- byYear(TQ,i,ymin,ymax)
  range <- first:last; names <- as.character(range)
  for(j in 1:length(years)) if(years[j]==first) break
  index <- j:(j+length(range)-1); D <- value[index]
  if(!instant) D <- cumsum(value)[index]
  if(is.null(lab)) lab <- author
  if(is.character(PDF)) {Pdf <- PDF; PDF <- TRUE} else {
    if(PDF) Pdf <- paste("si",author,".pdf",sep="") }
  if(PDF) pdf(Pdf,width=w,height=h)
  par(mar=c(6,4,4,4))
  barplot(height=D, col=col, names.arg=names, las=2, cex.axis=cex.axis,
    cex.names=cex.names, space=0, border = NA,
    ylim=ylim, xpd=xpd, ... )
  if(is.null(ylab)) ylab <- 0.9*if(is.null(ylim)) max(D) else ylim[2] 
  text(xlab,ylab,lab,pos=4,cex=cex.lab,...)
  if(PDF) dev.off() 
}
```

```
coHist <- function(H1,H2,first,last,lab=NULL,PDF=FALSE,w=6,h=4.2,
  ylim=NULL,col=c("purple4","royalblue1","tomato1"),cex.axis=0.7,
  cex.names=0.7,xpd=FALSE,xlab=0,ylab=NULL,cex.lab=0.8,...){
  author1 <- H1[[1]]; TQ1 <- H1[[2]]; author2 <- H2[[1]]; TQ2 <- H2[[2]]
  i <- 1; while(TQ1[i,3]<=0) i <- i+1
  ymin <- min(first,TQ1[i,1]); ymax <- max(last,TQ1[nrow(TQ1),2])
  j <- 1; while(TQ2[j,3]<=0) j <- j+1
  ymin <- min(ymin,TQ2[j,1]); ymax <- max(ymax,TQ2[nrow(TQ2),2])
  years <- ymin:ymax  
  value1 <- byYear(TQ1,i,ymin,ymax); value2 <- byYear(TQ2,j,ymin,ymax)
  range <- first:last; names <- as.character(range)
  c <- pmin(value1,value2); a <- value1-c; b <- value2-c
  for(j in 1:length(years)) if(years[j]==first) break
  index <- j:(j+length(range)-1)  
  D <- rbind(c[index],a[index],b[index])
  if(is.null(lab)) lab <- paste(author1,"+",author2,sep="")
  if(is.character(PDF)) {Pdf <- PDF; PDF <- TRUE} else {
    if(PDF) Pdf <- paste("co",lab,".pdf",sep="") }
  if(PDF) pdf(Pdf,width=w,height=h)
  par(mar=c(6,4,4,4))
  barplot(height=D, col=col, names.arg=names, las=2,
    cex.axis=cex.axis, cex.names=cex.names, space=0, border = NA,
    ylim=ylim, xpd=xpd, ... )
  if(is.null(ylab)) ylab <- 0.9*if(is.null(ylim)) 
    max(value1[index],value2[index]) else ylim[2] 
  text(xlab,ylab,lab,pos=4,cex=cex.lab,...)
  if(PDF) dev.off() 
}
```
