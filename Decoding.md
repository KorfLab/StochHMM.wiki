StochHMM implements 3 traditional way of decoding (Viterbi, N-Best Viterbi, Posterior)

##Viterbi
Viterbi decoding produces the most probable path of states through the complete sequence (Overall Best path).

```

trell.viterbi();
```

##N-Best Viterbi
N-best Viterbi allows the user to get the nth best path.  However, it is very memory intensive, because you have to store (n) viterbi scores and the traceback for the score for each state. 

##Posterior
Posterior decoding produces the traceback that is the most likely state at every position of the sequence.  
Where the Viterbi is the best overall, the posterior is the best at each position.   It may produce a path that is not valid according the topology of the model.




#Stochastic Sampling
##Stochastic Forward


##Stochastic Viterbi


##Stochastic Posterior

