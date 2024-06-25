Training consists of having the [[LLM]] trained on a large corpus of text to predict the next [[token|Tokenization]] of a sentence correctly. The goal is to adjust the model's parameters to maximize the probability of the observed data.

Typically a model is trained on a very large general dataset of texts from the Internet, such as [The Pile](https://pile.eleuther.ai/) or [CommonCrawl](https://commoncrawl.org/). Sometimes also more specific datasets are used, such as the [Stackoverflow Posts](https://huggingface.co/datasets/mikex86/stackoverflow-posts) dataset.

The model learns to predict the next token in a sequence by adjusting its parameters to maximize the probability of outputting the correct next token from the training data.