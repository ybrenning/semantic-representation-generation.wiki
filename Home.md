# Overview

This repository aims to implement a dataset generation approach based on a probabilistic synchronous context-free grammar (SCFG). The result is a corpus of English sentences, each one paired with their semantic representation. 

For example, the sentence "A cat wanted to sleep." would have the following semantic representation in COGS logical form:

```text
cat(x_1) AND want.agent(x_2,x_1) AND want.xcomp(x_2, x_4) AND sleep.agent(x_4,x_1)
```


Based on the provided grammar and the derivations included in the prompt, we can use different rules to generate training and generalization sets similar to SLOG.

# Script usage

The script `main.py` executes the main pipeline for a given set of parameters which are passed in as command line arguments. Run the main script with the `-h` flag for information on the possible arguments:

```text
$ python3 main.py -h
usage: main.py [-h] [-rt REC_DEPTH_TRAIN] [-rg REC_DEPTH_GEN] [-v] {batch,slog-rec_pp,slog-rec-cp,slog-rec_center_emb,Ellipsis} grammar_path n_prompts n_batches

Execute data generation pipeline

positional arguments:
  {batch,slog-rec_pp,slog-rec-cp,slog-rec_center_emb,Ellipsis}
                        Type of generation to attempt (batch or slog)
  grammar_path          Path to the IRTG grammar file
  n_prompts             Number of times to prompt the model
  n_batches             Number of batches per prompt

options:
  -h, --help            show this help message and exit
  -rt REC_DEPTH_TRAIN, --rec_depth_train REC_DEPTH_TRAIN
                        Recursion depth for train sentences
  -rg REC_DEPTH_GEN, --rec_depth_gen REC_DEPTH_GEN
                        Recursion depth for generalization sentences
  -v, --verbose         Enable verbose output
```

The first argument is the type of dataset to generate. Originally this project concerns itself with generating batches of six sentences based on different derivations, which we refer to as the `batch` dataset type within this script.

The other dataset types have the prefix `slog-`, meaning they are based on sentence types found in the SLOG paper. These follow a different generation logic and are thus handled separately from the `batch` dataset type. Instead of generating six sentences that use consistent main subjects, objects, verbs, we generate a certain number of `train` and `generalization` sentences. Note that as with SLOG, these "pairs" do not necessarily have subjects/objects etc. in common.

Based on the type of dataset and grammar, the script prompts a GPT model, saves and formats its response (a list of English sentences) and then evaluates the sentences that have been generated. The evaluation process makes use of a parser and the Semantics grammar in order to check whether a sentence is valid or not. Any invalid sentences are discarded, and the generation loop is repeated until the desired number of sentences is generated.

The arguments `n_prompts` and `n_batches` are provided as integers and implicitly specify the number of sentences to generate. In the case of `batch` mode, the script runs until `n_prompts * n_batches * 6` sentences are generated. In the case of SLOG-like datasets, we treat the sentence pairs as batches of size two and thus generate `n_prompts * n_batches * 2` sentences per script execution.

Some SLOG dataset types are based on recursive patterns, such as embedded prepositional phrases. In these cases, the recursion depths for train and generalization must be provided as integers between 2 and 5.

Finally, we can enable verbose output for the pipeline which will explicitly output information such as the prompt itself, the raw GPT response, parser information, evaluation metrics and output directories.

# Project structure

The main directories used during generation and evaluation are the `output` and `data` directories. During the generation loop, the `output` directory is used to separate the generated sentence types for parsing with each grammar. The `english` directory contains the formatted sentences themselves, the `varfree_lf` directory contains outputs of the resulting parses. 

While the generation loop continues to run, a list of valid sentences and their representations is iteratively built as the invalid sentences are discarded. When the desired number of sentences has been generated, the results are placed within the same file and put in the `data` directory. Through a final postprocessing step the representations are transformed to their COGS logical form and saved in a `tsv` table with their corresponding English sentences.

In other words, `output` contains raw formatted outputs, `data` contains the final valid datasets. 