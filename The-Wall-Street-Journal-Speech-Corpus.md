This page serves to outline the repository's treatment of the WSJ corpus, as well as any information one should know when working with the corpus.

## Summary

The [Wall Street Journal CSR Corpus](https://www.aclweb.org/anthology/H92-1073.pdf) contains both no-audio and dictated portions of the Wall Street Journal newspaper. The corpus contains about 80 hours of recorded speech in the standard training condition. Evaluation has been traditionally performed at the word-level, though character-level evaluations do exist.

Though the corpus has additional training and test data, the "standard" paradigm is to factor training data into two conditions (SI-84 or SI-284), choose one of two test suites ('92 or '93), and one vocabulary size (5k closed or 20k open). The latter option of each is considered the "more standard" one, though Kaldi likes to report on the '92 set.

## Acquisition

The corpus spans multiple LDC entries:

- WSJ0: [LDC93S6A](https://catalog.ldc.upenn.edu/LDC93S6A) or [LDC93S6B](https://catalog.ldc.upenn.edu/LDC93S6B).
  The earlier release. Contains Speaker-Independent entries for 84 speakers (the so-called SI-84 data) and the development
  and evaluation data from November 1992. The corpus description paper is based on this.
- WSJ1: [LDC94S13A](https://catalog.ldc.upenn.edu/LDC94S13A/) or [LDC94S13B](https://catalog.ldc.upenn.edu/LDC94S13B/).
  The later release. Adds 200 new non-journal Speaker-Independent entries. When added to SI-84, the total dataset
  is called SI-284.

The latter options (*B) only features Sennheiser data, but that's all that's needed.

## Detailed description

Documentation for the corpus is labyrinthine because the corpus itself has too many branching goals. I admit that I might not have everything down perfectly - corrections are appreciated.

The WSJ0 corpus was considered a "pilot" corpus, intended to be extended into a much greater thing. First, a large portion of Wall Street Journal news articles were scrubbed to get prompts. 10% of the text was held out for testing, leaving the remaining 90% available for training. All that training data can be used for language modelling, but only a portion was then dictated. The recorded portion is split into three tranches based on intent: Speaker-Independent (SI) training, Speaker-Dependent (SD) training, and Longitudinal Speaker-Dependent (LSD) training. The tranches are roughly equal in size, but have different balances of speakers and utterances: the SI set has 84 speakers with about 100 utterances per speaker, the SD set has 12 speakers with about 600 utterances per speaker, and the LSD set has 3 speakers with about 2400 utterances per speaker. The SI and SD tranches are non-overlapping, but the LSD speakers are a strict subset of the SD ones.

The [Nov '92 eval set](https://catalog.ldc.upenn.edu/docs/LDC93S6B/csrnov92.html) is a suite of tests, though nobody cares about most of them. For each test partition, there is a corresponding dev partition that is about the same size. The primary division is between Speaker-Independent testing and Speaker-Dependent testing. The former tests on 8 brand-new speakers (with 8 other brand-new speakers in the dev set); the latter tests on the same 12 speakers from the SD partition. Within each split, utterances are broken down into "verbalized punctuation" and "non-verbalized punctuation." Each division is further broken down into a closed vocabulary of ~5,000 words (no words outside) and an open vocabulary of ~20,000 words. Saying 20k words for the open condition is a tad misleading, however, since the full vocabulary is about 64k words with the 20k being the most frequent (with 97.8% coverage) and the realized vocabulary within the test set is about 13k words (though not guaranteed to fully match the 20k). It appears the 20k is a mere guideline, with the corpus description paper noting

> Since this data set was produced in a vocabulary-insensitive manner, it can be used without bias for open and closed recognition vocabulary testing at any vocabulary size up to 64K words.

The Nov '93 eval set seems to corroborate this perspective, given it no longer refers to the test sets as the "20K" condition but the "64K" condition, with a significance test comparing *against* a pre-trained language model with a 20K vocabulary size. Regardless, it appears nowadays that we use as many words of the 64K as is possible, with most Kaldi recipes relying on a "big dictionary" model that is extended to training OOVs.

Returning to the '92 eval set, the instructions strongly advise testing: a) the spontaneous speech partition (neither the 5k or 20k condition - I haven't talked about it); b) the alternative microphone condition on 5k closed read; and c), qoute

> OPEN VOCABULARIES -- Test on 8 SI speakers, read speech, 40 NVP utts per speaker, Sennheiser mic, either 5K or 20K vocabulary.

First off, forget about a) and b) -- nobody does them. The use of the word "OPEN" seems to suggest that we're using the 64K test data in c) regardless of whether we use the 5K or 20K language model. Fortunately, this interpretation fell by the wayside very quickly as [HTK](http://mi.eng.cam.ac.uk/reports/svr-ftp/auto-pdf/woodland_icassp94.pdf) divided c) into two more sensible tasks: run one experiment on the 5k test set using the 5K closed vocabulary, and one on the 64k test set using the 20k open vocabulary.

In addition, none of the "strongly recommended" tests mention "verbalized pronunciation" or the speaker dependent test set. In effect, only a small portion of the WSJ test data is actually ever used: 330 utterances across 8 speakers of read speech in the non-verbalized, open vocabulary SI condition, and 333 utterances across 8 other speakers of read speech in the non-verbalized, closed vocabulary SI condition.

Though the task guidelines allow any one of the SI, SD, or LSD to be used as training data, the mismatch between training and testing conditions likely made the SD and LSD tranches less attractive. By now, I doubt many know that the SD or LSD data exist. It's also worth mentioning that even though testing can be performed solely on the non-verbalized punctuation tests, the verbalized punctuation training data is usually used in addition to the non-verbalized.

We evaluate a test set using the "standard" [Word Error Rate (WER)](https://en.wikipedia.org/wiki/Word_error_rate) score. A technical point: while the WER definition is agreed upon, how to determine the alignment, namely what are insertions, deletions, and substitutions, is not terribly clear. [This is a good article](https://doi.org/10.1006/csla.1998.0101) on the topic as well as the ARPA CSR initiative (which includes the WSJ). The crux is that a reference text is aligned to a hypothesis text using the Levenshtein distance with modifiable insertion, deletion, and substitution penalties. When the penalties are all 1, the Levenshtein distance need only be divided by the reference length in order to acquire *a* WER. It looks like [Kaldi](https://groups.google.com/d/topic/kaldi-help/iHTbevxqOhg/discussion) and [CMU Sphinx](https://github.com/cmusphinx/sphinxtrain/blob/eb8bfba148a07424c9d7fc283a45975e344f1b9d/scripts/decode/word_align.pl#L263)
use the uniform 1 penalties. However, AFAICT, the testing guidelines viz. [NIST](https://www.nist.gov/itl/iad/mig/tools)
and implemented in [HTK](https://www.keithv.com/software/htk/) use weights 3, 3, and 4 respectively. The latter penalties are the more "correct" since both the '92 and '93 set endorse them but, given the popularity of Kaldi, I suspect the former are the more popular. This *may* be simple pedantry, with negligible effects on WER, but no need to tempt fate.