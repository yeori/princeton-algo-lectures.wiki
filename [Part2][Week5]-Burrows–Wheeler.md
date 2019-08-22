# Overview



## 1. transform()

Lets say the origin text `ZEBRA` is transformed.

Each i-th character is replaced with  character at position i-1. if i-1 < 0, then character at L-1 is used.

```
suffix replacement

                suffix
                --------
  +---------> A ZEBRA(0)
  | +-------> Z EBRAZ(1)
  | | +-----> E BRAZE(2)
  | | | +---> B RAZEB(3)
  | | | | +-> R AZEBR(4)
  | | | | |
  Z E B R A : origin text

```
* suffix starting with `EB..` is replaced with `Z`
* suffix starting with `RA..` is replaces with `B`

But, _BWT_(Burrrows-Wheeler Transform) is used to cluster the characters. In order to do it, suffix strings are sorted by lexicographical order.

```
 ------------- --------------
 origin suffix  sorted suffix
 ------------- --------------
 ZEBRA(0) A     AZEBR(4) R 
 EBRAZ(1) Z     BRAZE(2) E 
 BRAZE(2) E     EBRAZ(1) Z 
 RAZEB(3) B     RAZEB(3) B 
 AZEBR(4) R     ZEBRA(0) A
```

and the text `REZBA` is the result we want to get.

Besides it, for inverse transformation to decode `REZBA` the starting position should be sent, where first character is, in this case, `A` at `zebra(0)` is at 4-th in sorted order.

```
00 00 00 04 R E Z B A
```