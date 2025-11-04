# GPT Prompting for sentence generation

The first steps of the generation pipeline are 1) the creation of a prompt based on a CFG and sentence derivations and 2) the passing of the prompt to a GPT model a certain number of times. 

## Requirements

Besides having the `requirements.txt` installed in a virtual environment, it is necessary to have a valid OpenAI API key. Create a `.env` file in the `generation` directory with the variable `OPENAI_API_KEY` set to a valid key.

Furthermore, make sure the base grammar being used as part of the prompt has been properly preprocessed (see also: [Grammar Preprocessing page](https://github.com/ybrenning/semantic-representation-generation/wiki/Grammars#preprocessing)). In addition, make sure the base grammar corresponds to the type of dataset being generated (`dataset_type` argument).

For example, if the `dataset_type` is `slog-rec_pp`, make sure to provide the path to the correct corresponding file (`grammars/preprocessed-slog-rec_pp.irtg`), since this is what will be used as part of the prompt and the OOV check. Since we are using the English part of the base grammar as a part of a prompt, there are no hard constraints that prevent us from passing a misaligned grammar. As a result, pay special attention to providing a base grammar that corresponds to the type of dataset you wish to generate.