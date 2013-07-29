##Define User-defined Functions
```
StateFuncs default_functions;  //Create a StateFuncs with default functions 
```

##Import Model
```
//Create model
model hmm;

//Import model
hmm.import(filename,&default_functions);
```

##Import Sequences
```
//seqTracks handles importing all the sequences for a model
seqTracks jobs;
jobs.loadSeqs(hmm,seq_filename,FASTA);
seqJob *job=jobs.getJob();
```

##Decoding
```
//Create trellis and initialize with model and sequence
trellis trell(hmm,job->getSeqs());

//Perform viterbi
trell.viterbi();

//Create traceback path
traceback_path path(hmm)

//Get traceback
trell.traceback(path);

//Output traceback as State index
path.print_path();

//Output traceback as State label
path.print_label();

//Output traceback as GFF
path.print_gff();
```