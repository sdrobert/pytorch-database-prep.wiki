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

The WSJ0 corpus was considered a "pilot" corpus, intended to be extended into a much greater thing. First, a large portion of Wall Street Journal news articles were scrubbed to get prompts. 10% of the text was held out for testing, leaving the remaining 90% available for training. All that training data can be used for language modelling, but only a portion was then dictated. The recorded portion is split into three tranches based on intent: Speaker-Independent (SI) training, Speaker-Dependent (SD) training, and Longitudinal Speaker-Dependent (LSD) training. The tranches are roughly equal in size, but have different balances of speakers and utterances: the SI set has 84 speakers with about 100 utterances per speaker, the SD set has 12 speakers with about 600 utterances per speaker, and the LSD set has 3 speakers with about 2400 utterances per speaker. The SI and SD tranches are non-overlapping, but the LSD speakers are a strict subset of the SD ones. To make things more confusing, the tranches are also called SI-x, where x is its number of speakers (SI-84, SI-12, and SI-3).

The [Nov '92 eval set](https://catalog.ldc.upenn.edu/docs/LDC93S6B/csrnov92.html) is a suite of tests, though nobody cares about most of them. For each test partition, there is a corresponding dev partition that is about the same size. The primary division is between Speaker-Independent testing and Speaker-Dependent testing. The former tests on 8 brand-new speakers (with 8 other brand-new speakers in the dev set); the latter tests on the same 12 speakers from the SD partition. Within each split, utterances are broken down into "verbalized punctuation" and "non-verbalized punctuation." Each division is further broken down into a closed vocabulary of ~5,000 words (no words outside) and an open vocabulary of ~20,000 words. Saying 20k words for the open condition is a tad misleading, however, since the full vocabulary is about 64k words with the 20k being the most frequent (with 97.8% coverage) and the realized vocabulary within the test set is about 13k words (though not guaranteed to fully match the 20k). It appears the 20k is a mere guideline, with the corpus description paper noting

> Since this data set was produced in a vocabulary-insensitive manner, it can be used without bias for open and closed recognition vocabulary testing at any vocabulary size up to 64K words.

The Nov '93 eval set seems to corroborate this perspective, given it no longer refers to the test sets as the "20K" condition but the "64K" condition, with a significance test comparing *against* a pre-trained language model with a 20K vocabulary size. Regardless, it appears nowadays that we use as many words of the 64K as is possible, with most Kaldi recipes relying on a "big dictionary" model that is extended to training OOVs.

Much of the recipe standards appear to come from [HTK](http://mi.eng.cam.ac.uk/reports/svr-ftp/auto-pdf/woodland_icassp94.pdf), with some terminology adopted from [Kaldi recipes](https://github.com/kaldi-asr/kaldi/blob/master/egs/wsj/s5/local/wsj_data_prep.sh).