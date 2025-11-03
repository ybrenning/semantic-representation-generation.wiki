## Overview

This repository aims to implement a dataset generation approach based on a probabilistic synchronous context-free grammar (SCFG). The result is a corpus of English sentences, each one paired with their semantic representation. 

For example, the sentence "A cat wanted to sleep." would have the following semantic representation in COGS logical form:

```bash
cat(x_1) AND want.agent(x_2,x_1) AND want.xcomp(x_2, x_4) AND sleep.agent(x_4,x_1)
```


Based on the provided grammar and the derivations included in the prompt, we can use different rules to generate training and generalization sets similar to SLOG.

## Script usage

The script `main.py` executes the main pipeline for a given set of parameters which are passed in as command line arguments. Run the main script with the `-h` flag for information on the possible arguments:

```bash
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

Some SLOG dataset types are based on recursive patterns, such as embedded prepositional phrases. In these cases, the recursion depths for train and generalization must be provided as integers between 2 and 5.

Finally, we can enable verbose output for the pipeline which will explicitly output information such as the prompt itself, the raw GPT response, parser information, evaluation metrics and output directories.