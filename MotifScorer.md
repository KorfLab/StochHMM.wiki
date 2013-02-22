#RSS SPACER Sequence

##Track symbol Definitions **

```
<TRACK SYMBOL DEFINITIONS>
======================================================
TRACK1:	A,C,G,T
```

## Background Definitions **
```
<BACKGROUND DEFINITION>
======================================================
EMISSION:	TRACK1:	COUNTS
	ORDER:	0
25	25	25	25
```


## Threshold Definitions
```
<THRESHOLD DEFINITION>
======================================================
-10
```

## Undefined Spacer Definition
```
<SPACER DEFINITIONS>
======================================================
H7-SPACER-N1: 12,20,22
```

##Position Weight Definitions
```
<POSITION WEIGHT DEFINITIONS>
##################################################
NAME:	H1
TRANSITION:	H2
THRESHOLD: -100
EMISSION:	TRACK1:	COUNTS
	ORDER:	0
0	562	0	0
##################################################
...
##################################################
//END
```