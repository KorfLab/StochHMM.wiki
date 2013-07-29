##Define User-defined Functions
```
StateFuncs functions;  //Create a StateFuncs with default functions

//Defined PDF function for fair di emissions. Return probability
double fair(const double& val, const std::vector<double>* param){
	return 0.167;
}

//Loaded di function  Return probability
double loaded(const double& val, const std::vector<double>* param){
	if (val == 6.0){
		return 0.5;
	}
	
	return 0.1;
}


//Define State PDF Functions names- Correspond with those found in the model
functions.assignPDFFunction("FAIR", *fair);
functions.assignPDFFunction("LOADED", *loaded);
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