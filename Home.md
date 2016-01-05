Found this in 10.200.0.11
```
> mysql -u hguser -p
Enter password : hguser
use hg19;
show tables;
```
### track2GEO
![](https://dl.dropboxusercontent.com/spa/ry0atqxaxd315xf/irbypl2g.png)

---
#### the below are in the mysql database - hg19repeat

![](https://dl.dropboxusercontent.com/spa/ry0atqxaxd315xf/7lrd6k4h.png)
### geo2info
![](https://dl.dropboxusercontent.com/spa/ry0atqxaxd315xf/aycnwq4r.png)

### subfam2id
![](https://dl.dropboxusercontent.com/spa/ry0atqxaxd315xf/9w7mg6aw.png)
![](https://dl.dropboxusercontent.com/spa/ry0atqxaxd315xf/ivxxaqlf.png)
![](https://dl.dropboxusercontent.com/spa/ry0atqxaxd315xf/j5y84rg3.png)

### subfam2seq

```
select seq from subfam2seq;
```
![](https://dl.dropboxusercontent.com/spa/ry0atqxaxd315xf/2rhjtrec.png)
![](https://dl.dropboxusercontent.com/spa/ry0atqxaxd315xf/-5bv4e9j.png)
---

#### other tables
##### ratiomatrix
![](https://dl.dropboxusercontent.com/spa/ry0atqxaxd315xf/dzcohni8.png)
![](https://dl.dropboxusercontent.com/spa/ry0atqxaxd315xf/opsgcabt.png)
##### geo2id
![](https://dl.dropboxusercontent.com/spa/ry0atqxaxd315xf/yffc0z8z.png)
##### geo2tk
![](https://dl.dropboxusercontent.com/spa/ry0atqxaxd315xf/snf6mft2.png)
##### subfam2fragment
![](https://dl.dropboxusercontent.com/spa/ry0atqxaxd315xf/8uxbnd94.png)

----
getconsensuswig  :)

![](https://dl.dropboxusercontent.com/spa/ry0atqxaxd315xf/46ph-prc.png)

```
treatment_all: [
wgEncodeBroadHistoneGm12878H3k36me3StdRawDataRep2
wgEncodeBroadHistoneGm12878H3k36me3StdRawDataRep1

treatment_unique
wgEncodeBroadHistoneGm12878ControlStdRawDataRep2
wgEncodeBroadHistoneGm12878ControlStdRawDataRep1
```