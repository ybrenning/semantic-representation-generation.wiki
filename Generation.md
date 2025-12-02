# GPT Prompting for sentence generation

The first steps of the generation pipeline are 1) the creation of a prompt based on a CFG and sentence derivations and 2) the passing of the prompt to a GPT model a certain number of times. 

## Requirements

Besides having the `requirements.txt` installed in a virtual environment, it is necessary to have a valid OpenAI API key. Create a `.env` file in the `generation` directory with the variable `OPENAI_API_KEY` set to a valid key.

If you are using a custom grammar, make sure the base grammar being used as part of the prompt has been properly preprocessed (see also: [Grammar Preprocessing page](https://github.com/ybrenning/semantic-representation-generation/wiki/Grammars#preprocessing)).