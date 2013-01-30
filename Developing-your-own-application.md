#Linking to StochHMM Static Library


#Minimal Executable

```
#include <iostream>
#include <string>
#include "hmm.h"
#include "trellis.h"
#include "seqTracks.h"

int main(int argc, const char * argv[]){
    std::string model_file(argv[1]);
    std::string seq_file(argv[2]);

    model hmm;
    hmm.import(file,NULL);

    seqTracks jobs;
    jobs.loadSeqs(hmm,seq_file,FASTA);
    seqJob *job=jobs.getJob();

    trellis trell(hmm, job->getSeqs());    
    trell.viterbi();

    traceback_path pth(hmm);
    trell.traceback(pth);
    pth.print_gff();

    return 0;
}
```