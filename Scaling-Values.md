Scaling values section allows you define more complex scaling of scores and weights.

```
SCALING VALUES
====================================================================================================
SCALE:	HMMER
	VALUE:	P(X)	[1,2,3,4,5,6]
	SCALED:	LOG	[2,4,6,8,10,12]
	MIN_VALUE:	P(X)	0
	MIN_SCALED:	LOG	0
	MAX_VALUE:	P(X)	7
	MAX_SCALED:	LOG	14
SCALE:	SIDD
	VALUE:	LOG	[0,-0.2,-0.4,-0.6,-0.8,-1]
	SCALED:	P(X)	[0,1,2,3,4,5]
```
