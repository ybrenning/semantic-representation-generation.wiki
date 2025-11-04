## Overview

The `grammars` directory contains scripts used for preprocessing as well as the SCFGs themselves.

In general, the grammars are built upon and processed following SLOG's approach. A large portion of the terminal and non-terminal rules used in the grammars here are directly adapted from the IRTG (Interpreted Regular Tree Grammar) formatted rule sets in SLOG.

The main difference to the SLOG grammars can be found in the combinations of rule sets, the non-terminal rules (i.e., the lexicon) and an extra preprocessing script that separates the *English* and *Semantics* grammars.

## Preprocessing

The grammars are originally written as Jinja templates so that the rule enumeration and lexical rules can be rendered dynamically. This repo follows this approach exactly as it is detailed in SLOG's [`generation_scripts`](https://github.com/bingzhilee/SLOG/tree/main/generation_scripts) directory.

The `cogs-preprocess.py` script is directly adapted from SLOG and is used in conjunction with `specify_grammar.irtg` in order to dynamically render the final grammar from the templates. The naming convention for the outputs of this script is usually to prepend `preprocessed-` to the grammar name to avoid confusion with the original files.

## Example

For example, if we make modifications to the grammar recursively generating PPs of depth 2 (`slog-rec_pp_2.irtg`), we must first `include` it in the final line of `specify_grammar.irtg`:

```bash
{% set cnt = counter(1) %}

interpretation english: de.up.ling.irtg.algebra.StringAlgebra
interpretation semantics: de.saar.coli.algebra.OrderedFeatureTreeAlgebra


{% include 'lexicon.irtg' %}
{% include 'slog-rec_pp_2.irtg' %}
```

Then use the preprocess script to render the contents:

```bash
$ python3 cogs-preprocess.py specify_grammar.irtg > preprocessed-slog-rec_pp_2.irtg
```

This produces a synchronous probabilistic context-free grammar with rules like this:

```bash
S! -> r1792(NP_animate_nsubj, VP_external) 	[0.49]
  [english] *(?1, ?2)
  [semantics] pre_agent(?2, ?1)
```

For the generation step, we only need the *English* part of the grammar -- the *Semantics* will be used in order to parse the generated sentences later on.

So, we use `irtg2ebnf.py` to simply convert the IRTG format into the English-only rules which will be part of the prompt later on.

For example, we extract the English part of the preprocessed grammar above like this:

```bash
$ python3 irtg2ebnf.py preprocessed-slog-rec_pp_2.irtg
```

The resulting English grammar always has the same name as the original file, so `preprocessed-slog-rec_pp_2.ebnf`