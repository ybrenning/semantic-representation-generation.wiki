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
6. The doctor who the parent who the school notified called examines the patient.

The crucial differences are sentences three and five. Sentence three is essentially meant to mimic the inverse of sentence four, and sentence five adds an additional embedded clause to this. Importantly, this approach also maintains consistent *embedded* verbs.

### SLOG-like

We refer to the second type of dataset this repository aims to generate as the SLOG-like approach. Essentially, the different generalization cases that can be found in SLOG such as recursive prepositional phrases should be reproducible with this approach.

In this case, we treat the outputs as *batches of size two* (one being the training sentence, one being the generalization case), matching the original framework this project was based on.

Currently, we allow for recursive prepositional phrases and recursive complementary phrases.