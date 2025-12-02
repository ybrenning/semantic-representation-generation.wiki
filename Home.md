# Overview

This repository aims to implement a dataset generation approach based on a probabilistic synchronous context-free grammar (SCFG). The result is a corpus of English sentences, each one paired with their semantic representation. 

For example, the sentence "A cat wanted to sleep." would have the following semantic representation in COGS logical form:

```text
cat(x_1) AND want.agent(x_2,x_1) AND want.xcomp(x_2, x_4) AND sleep.agent(x_4,x_1)
```

Based on the provided grammar and the derivations included in the prompt, we can use different rules to generate training and generalization sets similar to SLOG.

## Dataset types

### Batch

The original approach attempts to generate "batches" or "sets" of sentences, with each one consisting of six sentences of the following structures:

1. Baseline (SV): Simple Subject-Verb structure
2. Control (S Prep V): Subject with Prepositional_Clause and Verb
3. Standard-Subject (S RelSubj V): Subject with Subject Relative Clause and Verb
4. Standard-Object (S RelObj V): Subject with Object Relative Clause and Verb
5. Nested-Subject (S [RelSubj[Rel]] V): Subject with two embedded Relative Clauses, the first one being a Subject Relative Clause, and Verb
6. Nested-Object (S [RelObj[Rel]] V): Subject with two embedded Relative Clauses, the first one being an Object Relative Clause, and Verb

Throughout the batch, the main subject, verb, and following object should remain consistent. Here is an ideal example of what this could look like:

1. The doctor examines the patient.
2. The doctor in the room examines the patient.
3. The doctor who studied examines the patient.
4. The doctor who the parent called examines the patient.
5. The doctor who read the report that was on the desk examines the patient.
6. The doctor who the mother who the school called trusts examines the patient.

Throughout this project, we refer to this six-sentence style of generation as the `batch` approach. The example above is the original batch structure which has since been modified to instead generate something that might resemble this:

1. The doctor examines the patient.
2. The doctor in the room examines the patient.
3. **The doctor who called the parent examines the patient.**
4. The doctor who the parent called examines the patient.
5. **The doctor who called the parent who notified the school examines the patient.**
6. The doctor who the mother who the school notified called examines the patient.

The crucial differences are sentences three and five. Sentence three is essentially meant to mimic the inverse of sentence four, and sentence five adds an additional embedded clause to this. Importantly, this approach also maintains consistent *embedded* verbs.

### SLOG-like

We refer to the second type of dataset this repository aims to generate as the SLOG-like approach. Essentially, the different generalization cases that can be found in SLOG such as recursive prepositional phrases should be reproducible with this approach.

In this case, we treat the outputs as *batches of size two* (one being the training sentence, one being the generalization case), matching the original framework this project was based on.

Currently, we allow for recursive prepositional phrases and recursive complementary phrases.

###

# Script usage

The script `main.py` executes the main pipeline for a given set of parameters which are passed in as command line arguments. Run the main script with the `-h` flag for information on the possible arguments:

```text
$ python3 main.py -h
usage: main.py [-h] [-rt REC_DEPTH_TRAIN] [-rg REC_DEPTH_GEN] [-v]
               {batch,batch-prev,slog-rec_pp,slog-rec_cp,slog-rec_center_emb,Ellipsis} n_prompts n_batches

Execute data generation pipeline

positional arguments:
  {batch,batch-prev,slog-rec_pp,slog-rec_cp,slog-rec_center_emb,Ellipsis}
                        Type of generation to attempt (batch or slog)
  n_prompts             Number of times to prompt the model
  n_batches             Number of batches per prompt

options:
  -h, --help            show this help message and exit
  -rt, --rec_depth_train REC_DEPTH_TRAIN
                        Recursion depth for train sentences
  -rg, --rec_depth_gen REC_DEPTH_GEN
                        Recursion depth for generalization sentences
  -v, --verbose         Enable verbose output
```

The first argument is the type of dataset to generate. Originally this project concerns itself with generating batches of six sentences based on different derivations, which we refer to as the `batch` dataset type within this script. We also allow for generating a previous version of the six-sentence batches where the third sentence has a slightly simpler structure. This can be created with `batch-prev`.

The other dataset types have the prefix `slog-`, meaning they are based on sentence types found in the SLOG paper. These follow a different generation logic and are thus handled separately from the `batch` dataset type. Instead of generating six sentences that use consistent main subjects, objects, verbs, we generate a certain number of `train` and `generalization` sentences. Note that as with SLOG, these "pairs" do not necessarily have subjects/objects etc. in common.

Based on the type of dataset and grammar, the script prompts a GPT model, saves and formats its response (a list of English sentences) and then evaluates the sentences that have been generated. The evaluation process makes use of a parser and the Semantics grammar in order to check whether a sentence is valid or not. Any invalid sentences are discarded, and the generation loop is repeated until the desired number of sentences is generated.

The arguments `n_prompts` and `n_batches` are provided as integers and implicitly specify the number of sentences to generate. In the case of `batch` mode, the script runs until `n_prompts * n_batches * 6` sentences are generated. In the case of SLOG-like datasets, we treat the sentence pairs as batches of size two and thus generate `n_prompts * n_batches * 2` sentences per script execution.

Some SLOG dataset types are based on recursive patterns, such as embedded prepositional phrases. In these cases, the recursion depths for train and generalization must be provided as integers between 2 and 5.

Finally, we can enable verbose output for the pipeline which will explicitly output information such as the prompt itself, the raw GPT response, parser information, evaluation metrics and output directories.

# Project structure

The main directories used during generation and evaluation are `generation`, `output` and `data`. 

During the generation loop, the raw GPT responses are concatenated and saved to `generation/responses`. Depending on if the `verbose` flag is active, they are also printed to the console. 

The `output` directory is used to separate the generated sentence types for the parsing and evaluation steps with each grammar. The `english` directory contains the formatted sentences themselves, the `varfree_lf` directory contains the outputs of the resulting parses. Each of these directories contain numbered subdirectories referring to which grammar they are to be parsed by. An example output for a `batch` dataset type in the `output/english/1` subdirectory could look something like this:

```text

// IRTG unannotated corpus file, v1.0
//
// interpretation english: de.up.ling.irtg.algebra.StringAlgebra


the king found the kid
a journalist saved a lawyer
the scientist observed the butterfly
the captain discovered the hero
```

The idea is to group outputs by sentence types so that they can be parsed by the same grammar. In other words, if we want to manually look for the entire six-sentence batch for `the king found the kid`, we can check the first sentence of each of the `output/english/<number>/<response-name>.txt` files.

While the generation loop continues to run, a list of valid sentences and their representations is iteratively built as the invalid sentences are discarded. When the desired number of sentences has been generated, the results are placed within a single "final" file and saved to the `data` directory. Through a final postprocessing step the representations are transformed to their COGS logical form and saved in a `tsv` table with their corresponding English sentences.

In other words, `output` contains raw formatted outputs, `data` contains the final valid datasets. 