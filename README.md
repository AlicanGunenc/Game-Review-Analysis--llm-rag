# Steam Review Analysis with LLMs and RAG

What do players think about Cyberpunk 2077? This prototype classifies Steam reviews by sentiment and topic with Google Gemini, and answers questions about them using Retrieval-Augmented Generation (RAG).

## Results

- **584** unique English reviews after filtering (539 recommended, 45 not recommended)
- **94.7%** agreement between LLM sentiment and Steam’s recommendation label (balanced sample of 95)
- In the sample, negative reviews concentrate on **gameplay** and **bugs**; **general** comments are mostly positive, while **story** is mixed

![Sentiment by topic](sentiment_by_topic.png)

## How it works

1. **Collect:** up to 1,000 recent reviews from the Steam API (App ID 1091500); short and duplicate texts are removed.
2. **Classify:** Gemini Flash-Lite returns structured JSON with a sentiment and a topic for up to 50 reviews per recommendation group.
3. **Retrieve:** reviews are embedded with `intfloat/multilingual-e5-small`; the 15 most similar to a question are selected.
4. **Answer:** Gemini answers in English using only those reviews and cites their numbers.


## How to run

Open the notebook in Google Colab, run the cells in order and enter your own Gemini API key when prompted.

## Limitations

- The recommendation label is a proxy, not human-labelled sentiment.
- The sample is small and balanced, so it does not reflect overall player satisfaction. Some topics have very few reviews.
- RAG answers summarise the retrieved reviews only; they were not formally evaluated.

## Tech stack

Python, Google Gemini API, Sentence Transformers, NumPy, pandas, Pydantic, Matplotlib
