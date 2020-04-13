This page serves to outline this repository's treatment of the Gigaword Summarization Corpus, as well as any information one should be aware of when working with the corpus.

## Summary (heh)

The Gigaword Summarization Corpus (we call it GGWS for short, though this is not canon) is a collection of headlines and first sentences of news articles filtered from the [English Gigaword Corpus](https://catalog.ldc.upenn.edu/LDC2003T05). The task, pioneered by [Rush et al. 2015](https://www.aclweb.org/anthology/D15-1044/), is to predict the headline from the first sentence. Performance is evaluated using the [ROUGE metric](https://en.wikipedia.org/wiki/ROUGE_(metric)). While the original paper evaluated on the [DUC 2003](https://duc.nist.gov/duc2003/tasks.html) and [DUC 2004](https://duc.nist.gov/duc2004/tasks.html) test sets, these days only ROUGE scores on the held-out GGSW training and test sets are reported.

Relatively small and unstructured, GGSW is perfect for proof-of-concept work.

## Acquisition

Though the first version of the GGSW can be found [here](https://github.com/harvardnlp/sent-summary), we assume the [UniLM](https://github.com/microsoft/unilm) version of the database has been downloaded from [here](https://drive.google.com/open?id=1USoQ8lJgN8kAWnUnRrupMGrPMLlDVqlV).

Though the original Gigaword Corpus is licensed by the LDC, the GGSW appears to be MIT licensed. _Caveat Emptor_.

## Quickstart

The primary interface for GGWS is through `ggws.py`. As far as I can tell, there is no "standard" setup for the task. Various authors use different size vocabularies or even subwords. These commands create word-level sequences consisting of all the word types in the training set (about 124k words, excluding the words pre-filtered by the task developers).

```sh
GGWS=/path/to/unilm/version/of/ggws
python pytorch-database-prep/ggws.py data/ preamble $GGWS
python pytorch-database-prep/ggws.py data/ init_word
python pytorch-database-prep/ggws.py data/ torch_dir  # WARNING: takes a long time!
```

Upon completion, the `data/` directory will look something like

```
data/
    local/
    train/
        feat/
        ref/
    dev/
        feat/
        ref/
    test/
        feat/
    ext/
        id2token.txt
        token2id.txt
        train.sent.trn
        train.head.trn
        dev.sent.trn
        dev.head.trn
        test.sent.trn
        test.head.trn
        ...
```

Files in `feat/` and `ref/` have the file paths `(feat|ref)/sent_<partition>_<sent_no>.pt`, where `partition` is one of `train`, `dev`, or `test`, and `sent_no` is the 0-indexed sentence number from the original text files. Files in `feat/` are the first sentences of the articles; files in `ref/` are the headlines. The sentence files (in `feat/`) are token sequences of shape ``(S, 1)``, where `S` is the sentence length; the headline files in `ref/` are also token sequences but of shape ``(T,)``, where `T` is the headline length. The additional dimension in the sentence sequences allows `data/` to be batched using `pydrobert-pytorch`'s `SpectDataTrainingLoader` and `SpectDataEvaluationLoader`. However, there is no requirement to use these loaders - feel free to use your own. `token2id.txt` and `id2token.txt` map between token ids (numerical) and token types (strings).

## Implementation details

- `UNK` has been replaced with `<unk>` in the test set. `<unk>` was used in training anyway.
- The character `_` has been replaced with `#&95;` in transcriptions so that we can use the underscore for subwords.