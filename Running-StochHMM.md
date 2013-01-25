#Running StochHMM
Examples describe running StochHMM from within the bin/ folder.

***

##Example Viterbi Decoding
Viterbi scores are returned as natural log-values.

##Example 1  Path output
Perform viterbi decoding on Dice.fa using model Dice.hmm.  Output defaults to path. (Note: Path is the state, represented as a number. ie. First state in model gets assigned value "0", Second->"1"....)

###Command
```
$ ./StochHMM -model ../examples/Dice.hmm -seq ../examples/Dice.fa -viterbi
```

###Output
```
Viterbi Score: -539.062
0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 
1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 0 0 0 0 0 0 0 0 0 0 0 0 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 
1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 
0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 1 1 1 1 1 1 1 1 1 1 1 1 1 
0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 
0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 
1 0 0 0 0 0 0 0 0 0 0 0
```

##Example 2 Label Output
Perform viterbi decoding on Dice.fa using model Dice.hmm.  Output the traceback as the state Labels.

###Command
```
$ ./StochHMM -model ../examples/Dice.hmm -seq ../examples/Dice.fa -viterbi -label
```

###Output
```
Viterbi Score: -539.062
F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F 
L L L L L L L L L L L L L L L L L L F F F F F F F F F F F F L L L L L L L L L L L L L L L L L L 
L L L L L L L L L L L L L L L L F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F 
F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F L L L L L L L L L L L L L 
F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F 
F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F L L L L L L L L L L L L L L L L L L 
L F F F F F F F F F F F
```


##Example 3 GFF Output

###Command
```
$ ./StochHMM -model ../examples/Dice.hmm -seq ../examples/Dice.fa -viterbi -gff
```
###Output
```
>Dice	StochHMM	Fair	1	48	.	+
>Dice	StochHMM	Loaded	49	66	.	+
>Dice	StochHMM	Fair	67	78	.	+
>Dice	StochHMM	Loaded	79	112	.	+
>Dice	StochHMM	Fair	113	179	.	+
>Dice	StochHMM	Loaded	180	192	.	+
>Dice	StochHMM	Fair	193	270	.	+
>Dice	StochHMM	Loaded	271	289	.	+
>Dice	StochHMM	Fair	290	300	.	+
```
***

#Example Posterior Decoding

##Example 1 Posterior Traceback with Path Output

###Command
```
./StochHMM -model ../examples/Dice.hmm -seq ../examples/Dice.fa -posterior -path
```
 
###Output
```
0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 1 
1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 0 0 0 0 0 0 0 0 0 0 0 0 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 0 
0 0 0 0 0 0 0 0 1 1 1 1 1 1 1 1 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 1 1 1 1 1 1 1 1 1 0 0 0 0 0 0 
0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 1 1 1 1 1 1 1 1 1 1 1 1 1 
0 0 0 0 0 0 0 0 0 1 1 1 1 1 1 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 
0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 
1 0 0 0 0 0 0 0 0 0 0 0 
```

##Example 2 Posterior Traceback with Label Output

###Command
```
./StochHMM -model ../examples/Dice.hmm -seq ../examples/Dice.fa -posterior -label
```
 
###Output
```
F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F L 
L L L L L L L L L L L L L L L L L L F F F F F F F F F F F F L L L L L L L L L L L L L L L L L F 
F F F F F F F F L L L L L L L L F F F F F F F F F F F F F F F F F L L L L L L L L L F F F F F F 
F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F L L L L L L L L L L L L L 
F F F F F F F F F L L L L L L F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F F 
F F F F F F F F F F F F F F F F F F F F F F F F F F F F F L L L L L L L L L L L L L L L L L L L 
L F F F F F F F F F F F 
```


##Example 3 Posterior Traceback with GFF Output

###Command
```
./StochHMM -model ../examples/Dice.hmm -seq ../examples/Dice.fa -posterior -gff
```
 
###Output
```
>Dice	StochHMM	Fair	1	47	.	+
>Dice	StochHMM	Loaded	48	66	.	+
>Dice	StochHMM	Fair	67	78	.	+
>Dice	StochHMM	Loaded	79	95	.	+
>Dice	StochHMM	Fair	96	104	.	+
>Dice	StochHMM	Loaded	105	112	.	+
>Dice	StochHMM	Fair	113	129	.	+
>Dice	StochHMM	Loaded	130	138	.	+
>Dice	StochHMM	Fair	139	179	.	+
>Dice	StochHMM	Loaded	180	192	.	+
>Dice	StochHMM	Fair	193	201	.	+
>Dice	StochHMM	Loaded	202	207	.	+
>Dice	StochHMM	Fair	208	269	.	+
>Dice	StochHMM	Loaded	270	289	.	+
>Dice	StochHMM	Fair	290	300	.	+ 
```