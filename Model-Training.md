# Model Training

## Training Algorithms

MFCC delta + delta delta - extract MFCC feature vector (length 13) concatante with delta and delta delta features (total length 39)

LDA - Linear transformation which maximazes class separability

MLLT - maximaze likelihood transform

BMMI - 

MPE - 

Follow reference thesis p.27: https://github.com/oplatek/kaldi-thesis/blob/master/text/tags/oplatek_thesis014.pdf?raw=true

## Parameters

n-gram order - 1 or 2

beam width 

lattice beam width (has to be smaller than beam width)

They control WER versus computation time
