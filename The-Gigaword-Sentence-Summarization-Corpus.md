This page serves to outline this repository's treatment of the Gigaword Summarization Corpus, as well as any information one should be aware of when working with the corpus.

## Summary (heh)

The Gigaword Summarization Corpus (we call it GGWS for short, though this is not canon) is a collection of headlines and first sentences of news articles filtered from the [English Gigaword Corpus](https://catalog.ldc.upenn.edu/LDC2003T05). The task, pioneered by [Rush et al. 2015](https://www.aclweb.org/anthology/D15-1044/), is to predict the headline from the first sentence. Performance is evaluated using the [ROUGE metric](https://en.wikipedia.org/wiki/ROUGE_(metric)). While the original paper evaluated on the [DUC 2003](https://duc.nist.gov/duc2003/tasks.html) and [DUC 2004](https://duc.nist.gov/duc2004/tasks.html) test sets, these days only ROUGE scores on the held-out GGSW training and test sets are reported.

Relatively small and unstructured, GGSW is perfect for proof-of-concept work.

## Acquisition

Though the first version of the GGSW can be found [here](https://github.com/harvardnlp/sent-summary), we assume the [UniLM](https://github.com/microsoft/unilm) version of the database has been downloaded from [here](https://drive.google.com/open?id=1USoQ8lJgN8kAWnUnRrupMGrPMLlDVqlV).

Though the original Gigaword Corpus is licensed by the LDC, the GGSW appears to be MIT licensed. _Caveat Emptor_.

## Implementation details

- `UNK` has been replaced with `<unk>` in the test set. `<unk>` was used in training anyway.
- The character `_` has been replaced with `#&95;` in transcriptions so that we can use the underscore for subwords.