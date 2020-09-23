This page serves to outline the repository's treatment of the corpus, as well as any information one should know when working with the corpus.

## Summary

The [TIMIT Acoustic-Phonetic Continuous Speech Corpus](https://nvlpubs.nist.gov/nistpubs/Legacy/IR/nistir4930.pdf) is a very small corpus for recognizing sequences of phones instead of words. It was developed jointly by DARPA, Texas Instruments, and MIT, released in 1988. The training set clocks in at slightly over 3 hours and the core test set about 15 minutes. Speakers were classified into one of 8 American regional dialects (one being "Army brat").

## Acquisition

The corpus is available from the LDC under the listing [LDC935S1](https://catalog.ldc.upenn.edu/LDC93S1).

## Detailed descriptions

### SI, SA, and SX utterances

The full corpus, clocking in at about 5 hours, consists of 1260 SA utterances, 3150 SX utterances, and 1890 SI utterances. The SA utterances are read-aloud from two "dialect sentences" engineered to elicit shibboleths (idiosyncrasies that identify the dialect) by each speaker in the corpus. The SX utterances are read-aloud from a pool of 450 "phonetically compact" sentences (5 per speaker, with an overlap of 7 speakers per sentence) chosen to maximize coverage of pairs of phones. The SI utterances read-aloud from unique, "phonetically diverse" prompts, each uttered by only one speaker and each speaker given 3 to utter. These prompts maximize "allophonic variation," which can be read about in the tech report, but I can't be bothered.

If the full corpus is about 5 hours, why do we only account for about 3 and a half in the summary above? The answer is that all SA utterances are discarded. This is because both a) the SA utterances feature speakers from the test set (though this is easily remedied by merely excluding speakers from the test sets), and b) because the SA utterances are based on only two prompts, which can bias the trained model to those specific phone sequences. The latter point is merely concern for our model's well-being (aww), so as long as you protect against the former there isn't an obligation (besides legacy and comparability) to exclude _all_ SA utterances, which could give you another hour of training data. I think the choice of dev set, discussed below, was far more gauche than this.

### Partitions and the mystery development set

Because Kaldi is such a popular repository that many rely on to at least set up their databases, the train/dev/test split they've provided has become the de facto standard. However, the official documentation only specifies a training partition, a "full" test partition, and a "core" test partition.

The core test set features all utterances of two male and one female speaker of eight different dialects; the full test set includes the core test speakers as well as any speakers that read-aloud the same prompts as the core test set. The training set consists of the remaining speakers, so, regardless of whether you use the core or full test set, the training data will not include the same prompts as the test.

A review from 2011 by [Lopes and Perdigao](https://www.intechopen.com/books/speech-technologies/phoneme-recognition-on-the-timit-database#fn1) reveals that there was still competition as to whether PERs should be reported for the full or core test set. Because the Kaldi dev set is a subset of the full-minus-core set, it must not have been standard until sometime later. The first Kaldi commit of the TIMIT recipe (including the dev set) was in 2012.

[Morris and Fossler-Lussier](https://ieeexplore.ieee.org/abstract/document/4451149) refer to the MIT development set of 50 speakers back in 2008. Following Jim Glass back in time, there is a paper from 1996 by [Glass et al.](https://ieeexplore.ieee.org/abstract/document/607261) referring to a development set of the same size. However, neither paper explicitly lists the set.

Regardless of the source, building a dev set out of the speakers in the test partition does allow for a slight advantage on the remaining test cases. Speakers were added to the full partition if any of their prompts matched those in the core partition, which means any speaker in this dev set is going to have at least one prompt in common with a speaker in the core test set. To me, this negates (or even reverses) any benefit to extracting the full test set in the first place. Precedence is a strange thing.