#Running StochHMM
Examples describe running StochHMM from within the bin/ folder.

***

#Example Viterbi Decoding
Viterbi scores are returned as natural log-values.

##Example 1  Path output
Perform viterbi decoding on Dice.fa using model Dice.hmm.  Output defaults to path. (Note: Path is the state, represented as a number. ie. First state in model gets assigned value "0", Second->"1"....)

###Command
```
$ ./stochHMM -model ../examples/Dice.hmm -seq ../examples/Dice.fa -viterbi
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
$ ./stochHMM -model ../examples/Dice.hmm -seq ../examples/Dice.fa -viterbi -label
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
$ ./stochHMM -model ../examples/Dice.hmm -seq ../examples/Dice.fa -viterbi -gff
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
./stochHMM -model ../examples/Dice.hmm -seq ../examples/Dice.fa -posterior -path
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
./stochHMM -model ../examples/Dice.hmm -seq ../examples/Dice.fa -posterior -label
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
./stochHMM -model ../examples/Dice.hmm -seq ../examples/Dice.fa -posterior -gff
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

***

#Example of Stochastic Viterbi Decoding
##Example 1 Stochastic Viterbi Traceback with GFF Output

###Command
```
./stochHMM -model ../examples/Dice.hmm -seq ../examples/Dice.fa -stochastic posterior -rep 3 -gff
```

Tracebacks are performed three times and each traceback is stored.  The number of times each unique traceback is kept track of and returned. 
 
###Output
```
Traceback occurred:	 1
>Dice	StochHMM	Fair	1	8	.	+
>Dice	StochHMM	Loaded	9	15	.	+
>Dice	StochHMM	Fair	16	45	.	+
>Dice	StochHMM	Loaded	46	67	.	+
>Dice	StochHMM	Fair	68	81	.	+
>Dice	StochHMM	Loaded	82	100	.	+
>Dice	StochHMM	Fair	101	101	.	+
>Dice	StochHMM	Loaded	102	114	.	+
>Dice	StochHMM	Fair	115	130	.	+
>Dice	StochHMM	Loaded	131	145	.	+
>Dice	StochHMM	Fair	146	178	.	+
>Dice	StochHMM	Loaded	179	192	.	+
>Dice	StochHMM	Fair	193	202	.	+
>Dice	StochHMM	Loaded	203	208	.	+
>Dice	StochHMM	Fair	209	258	.	+
>Dice	StochHMM	Loaded	259	260	.	+
>Dice	StochHMM	Fair	261	277	.	+
>Dice	StochHMM	Loaded	278	290	.	+
>Dice	StochHMM	Fair	291	300	.	+



Traceback occurred:	 1
>Dice	StochHMM	Fair	1	48	.	+
>Dice	StochHMM	Loaded	49	75	.	+
>Dice	StochHMM	Fair	76	81	.	+
>Dice	StochHMM	Loaded	82	91	.	+
>Dice	StochHMM	Fair	92	105	.	+
>Dice	StochHMM	Loaded	106	114	.	+
>Dice	StochHMM	Fair	115	118	.	+
>Dice	StochHMM	Loaded	119	119	.	+
>Dice	StochHMM	Fair	120	130	.	+
>Dice	StochHMM	Loaded	131	147	.	+
>Dice	StochHMM	Fair	148	190	.	+
>Dice	StochHMM	Loaded	191	194	.	+
>Dice	StochHMM	Fair	195	216	.	+
>Dice	StochHMM	Loaded	217	220	.	+
>Dice	StochHMM	Fair	221	276	.	+
>Dice	StochHMM	Loaded	277	290	.	+
>Dice	StochHMM	Fair	291	300	.	+



Traceback occurred:	 1
>Dice	StochHMM	Fair	1	50	.	+
>Dice	StochHMM	Loaded	51	69	.	+
>Dice	StochHMM	Fair	70	81	.	+
>Dice	StochHMM	Loaded	82	113	.	+
>Dice	StochHMM	Fair	114	130	.	+
>Dice	StochHMM	Loaded	131	141	.	+
>Dice	StochHMM	Fair	142	181	.	+
>Dice	StochHMM	Loaded	182	194	.	+
>Dice	StochHMM	Fair	195	201	.	+
>Dice	StochHMM	Loaded	202	212	.	+
>Dice	StochHMM	Fair	213	274	.	+
>Dice	StochHMM	Loaded	275	291	.	+
>Dice	StochHMM	Fair	292	300	.	+ 
```