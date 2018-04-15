Welcome to the Very cold wiki!

# data prep

The output of the data preparation stage consists of two sets of things. One relates to "the data" (directories like data/train/) and one relates to "the language" (directories like data/lang/).

The "data" part relates to the specific recordings you have, and the "lang" part contains things that relate more to the language itself, such as the lexicon, the phone set, and various extra information about the phone set that Kaldi needs. 

## data - Files you need to create yourself

### text - <utterance-id> <transcription of this utterance>

**we'll put speaker-id as the prefix of the utterance id.**

we don't have to make sure that all words in this file are in our vocabulary; out of vocabulary words will get mapped to a word specified in the file data/lang/oov.txt.

### utt2spk and spk2utt - <utterance-id> <speaker> and vice versa.

need to match. not recommended to separate words by underscore, if needed use dash '-'.

### wav.scp - <recording-id> <extended-filename>

we won't record in one recording more than one utterance so recording-id will be the same as utterance id.
extended-filename will be the path to that recording.

### segments - <utterance-id> <recording-id> <segment-begin> <segment-end>
segments file won't be needed since each recording will have one utterance in it. therefore no need to split it to segments.












