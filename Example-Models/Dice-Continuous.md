##Occasionally Dishonest Casino Model

[Durbin, R., Eddy, S., Krogh, A., Mitchison, G., Biological Sequence Analysis: Probabilistic models of proteins and nucleic acids. Cambride University Press, 1998, pg 54]

This model uses Continuous emission functions which are defined at compile time. 

```
//Defined PDF function for emissions. Return log of probability
double fair(const double& val, const std::vector<double>& param){
	return log(0.167);
}

//Loaded di function  Return log of probability
double loaded(const double& val, const std::vector<double>& param){
	if (val == 6.0){
		return log(0.5);
	}
	
	return log(0.1);
}

...

//Define State PDF functions
StateFuncs functions;
functions.assignPDFFunction("FAIR", *fair);
functions.assignPDFFunction("LOADED", *loaded);

...
//Import Dice Model and hand defined PDF functions
hmm.import(model_file,&functions);
...
``` 

##MODEL FILE

```
#STOCHHMM MODEL FILE
<MODEL INFORMATION>
======================================================
MODEL_NAME:	CASINO DICE MODEL
MODEL_DESCRIPTION:	Taken from CH3 Durbin/Eddy
MODEL_CREATION_DATE:	August 28,2009

<TRACK SYMBOL DEFINITIONS>
======================================================
DICE:	REAL_NUMBER

<STATE DEFINITIONS>
#############################################
STATE:	
	NAME:	INIT
TRANSITION:	STANDARD: P(X)
	FAIR:	0.5
	LOADED:	0.5
#############################################
STATE:	
	NAME:	FAIR
	PATH_LABEL:	F
	GFF_DESC:	FAIR
TRANSITION:	STANDARD: P(X)
	FAIR:	0.95
	LOADED:	0.05
	END:	1
EMISSION:	DICE: CONTINUOUS
	PDF: FAIR	PARAMETERS: 1,2,3,4,5
#############################################
STATE:
	NAME:	LOADED
	PATH_LABEL:	L
	GFF_DESC:	LOADED
TRANSITION:	STANDARD: P(X)
	FAIR:	0.1
	LOADED:	0.9
	END:	1
EMISSION:	DICE: CONTINUOUS
	PDF: LOADED	PARAMETERS: 6,7,8,9,10
#############################################
//END
```