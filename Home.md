Welcome to the Very cold wiki!

# data prep

The output of the data preparation stage consists of two sets of things. One relates to "the data" (directories like data/train/) and one relates to "the language" (directories like data/lang/).

The "data" part relates to the specific recordings you have, and the "lang" part contains things that relate more to the language itself, such as the lexicon, the phone set, and various extra information about the phone set that Kaldi needs. 

## data - Files you need to create yourself

### text - <utterance-id> <transcription of this utterance>

**we'll put speaker-id as the prefix of the utterance id.**

we don't have to make sure that all words in this file are in our vocabulary; out of vocabulary words will get mapped to a word specified in the file data/lang/oov.txt.

### spk2utt - <speaker>  <utterance-id>.

need to match to utt2spk. not recommended to separate words by underscore, if needed use dash '-'.

### utt2spk - <utterance-id> <speaker> 

If we don't have information at all about the speaker identities, we'll make the speaker-ids the same as the utterance-ids. <utterance-id> <utterance-id>. (**not global**).


### wav.scp - <recording-id> <extended-filename>

we won't record in one recording more than one utterance so recording-id will be the same as utterance id.
extended-filename will be the path to that recording.

### segments - <utterance-id> <recording-id> <segment-begin> <segment-end>
segments file won't be needed since each recording will have one utterance in it. therefore no need to split it to segments.

### "reco2file_and_channel" - <recording-id> <filename> <recording-side (A or B)>

Only used when scoring (measuring error rates) with NIST's "sclite" tool.
recording side is the channel representing who is talking (like a telephone).


### spk2gender - <speaker> <gender> 

not in the kaldi system build, exists in some setups.


all files need to be sorted in the order C++ sorts strings. (make sure when you sort that you have the shell variable LC_ALL defined as "C" - export LC_ALL=C)










