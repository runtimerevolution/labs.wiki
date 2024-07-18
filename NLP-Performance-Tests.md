# How summaries are built

The `NLP_Interface` class includes two methods for summarizing text: `summarization` and `spacy_summarization`. Here's an explanation of how each of these functions works to obtain a summary of the text:

### 1. `summarization` Method

This method leverages a pre-trained transformer model for text summarization provided by the Hugging Face `transformers` library. Here’s a step-by-step breakdown of how it works:

1. **Tokenization**:
   - The input text is tokenized using the SpaCy model loaded in `self.nlp`.

2. **Determine Summary Length**:
   - Calculate the minimum and maximum length for the summary based on the input text length and the `percentage` parameter. The `percentage` parameter determines the proportion of the text to keep in the summary.

3. **Load Summarization Pipeline**:
   - Use the `pipeline` function from the `transformers` library to create a summarization pipeline with the model specified in `SUMMARIZATION_MODEL`, in this case the model facebook/bart-large-cnn.

4. **Generate Summary**:
   - Pass the input text to the summarization pipeline along with the calculated `max_length` and `min_length` parameters. The pipeline processes the text and generates a summary.

5. **Return Summary**:
   - Extract and return the summary text from the pipeline's output.

### 2. `spacy_summarization` Method

This method implements a custom extractive summarization technique using SpaCy for natural language processing. Here’s how it works:

1. **Tokenization**:
   - Tokenize the input text using the SpaCy model loaded in `self.nlp`.

2. **Text Cleaning and Vectorization**:
   - Create a frequency dictionary `freq_of_word` for the words in the text, ignoring stop words and punctuation.
   - Normalize the word frequencies by dividing each frequency by the maximum frequency in the dictionary.

3. **Sentence Scoring**:
   - Identify the sentences in the text using `doc.sents`.
   - Score each sentence based on the sum of normalized frequencies of the words it contains.

4. **Select Top Sentences**:
   - Calculate the number of sentences to include in the summary based on the `percentage` parameter.
   - Use the `nlargest` function to select the top-scoring sentences.

5. **Sort and Prepare Final Summary**:
   - Sort the selected sentences based on their original order in the text.
   - Join the sorted sentences to form the final summary.

6. **Return Summary**:
   - Convert the list of selected sentences into a string and return it as the summary.

### Comparison and Use Cases

- **summarization**:
  - **Pros**: Utilizes a pre-trained transformer model, which can generate high-quality summaries by understanding the context and semantics of the text.
  - **Cons**: Requires more computational resources and may be slower, especially for longer texts.

- **spacy_summarization**:
  - **Pros**: Custom implementation that is faster and lightweight as it uses frequency-based extractive summarization.
  - **Cons**: May not capture the context and nuances as effectively as a transformer-based model, since it relies on word frequency and sentence scoring.

Both methods are useful depending on the requirements and constraints of the task at hand. The `summarization` method is suitable for generating more coherent and contextually accurate summaries, while the `spacy_summarization` method is suitable for quick and resource-efficient summarization tasks.

# The test flow

The test flow is presented below.

```mermaid
stateDiagram-v2
    start --> Initialize_text_samples
    Initialize_text_samples --> Perform_SpaCy_summarization
    Perform_SpaCy_summarization --> Record_SpaCy_results
    Record_SpaCy_results --> Perform_Hugging_Face_summarization
    Perform_Hugging_Face_summarization --> Record_Hugging_Face_results
    Record_Hugging_Face_results --> Evaluate_summary_quality
    Evaluate_summary_quality --> Combine_results_for_comparison
    Combine_results_for_comparison --> Save_combined_results
    Save_combined_results --> End
```

## Flow states

### Initialize_text_samples

There were used 7 sample texts for testing, 3 of them were just random text from a random subjects, the other 4 were real-life github issues.
These texts ranged from 42 to 1518 characters in length.
For each sample there were created 6 reference summaries of around the following lengths: 50, 100, 200, 300, 500, 1000.
These summaries were created for performance evaluation purposes. At the final stage of this flow, the summaries produced by each function described above will be scored, by comparing them to these reference summaries.

Note: When the reference length is greater then the length of the text, the reference summary is equal to the original sample text.

### Perform_SpaCy_summarization

For each text sample and reference length, there is created a summary by using the `spacy_summarization` method.

### Record_SpaCy_results

After the generation of the summaries, these are stored in a CSV file.

### Perform_Hugging_Face_summarization

For each text sample and reference length, there is created a summary by using the `summarization` method.

### Record_Hugging_Face_results

After the generation of the summaries, these are stored in a CSV file.

### Evaluate_summary_quality

#### Understanding ROUGE Scores
ROUGE (Recall-Oriented Understudy for Gisting Evaluation) is a set of metrics used to evaluate the quality of a summary by comparing it to a reference summary. Here's how it works:

ROUGE-1 (Unigram):

What it Measures: ROUGE-1 looks at single words (unigrams) in the summary and the reference.
How it Works: It counts how many words in the summary match words in the reference.

ROUGE-2 (Bigram):

What it Measures: ROUGE-2 looks at pairs of consecutive words (bigrams) in the summary and the reference.
How it Works: It counts how many word pairs in the summary match word pairs in the reference.

ROUGE-L (Longest Common Subsequence):

What it Measures: ROUGE-L looks at the longest sequence of words that appear in both the summary and the reference in the same order.
How it Works: It finds the longest matching sequence of words between the summary and the reference, even if they are not next to each other.

#### How We Use These Scores

For each row in our data tables, we have a reference summary and a summary.
We use the evaluate_summary_quality function to calculate ROUGE-1, ROUGE-2, and ROUGE-L scores for these texts.
After calculating ROUGE-1, ROUGE-2, and ROUGE-L, we take their average to get a single quality score.
This average score gives us a balanced measure of how good the summary is compared to the reference.

### Combine_results_for_comparison

After scoring each and every single summary of both methods, these are put together in a single dataframe.

### Save_combined_results

Finally, the results are stored in a CSV file.


# Results

  | spacy | huggingface
-- | -- | --
total execution time (seconds) | 15.29 | 496.37
average execution time (seconds/summary) | 0.36 | 11.82

