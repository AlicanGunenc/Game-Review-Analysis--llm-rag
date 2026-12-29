Steam Review Analysis with LLMs and RAG

What do players think about Cyberpunk 2077? This prototype classifies Steam reviews by sentiment and topic with Google Gemini, and answers questions about them using Retrieval-Augmented Generation (RAG).

Results
527 unique English reviews after filtering (487 recommended, 40 not recommended)
98.9% agreement between LLM sentiment and Steam’s recommendation label (balanced sample of 90)
In the sample, negative reviews concentrate on bugs and gameplay; story and general comments are mostly positive

Sentiment by topic

How it works
Collect: up to 1,000 recent reviews from the Steam API (App ID 1091500); short and duplicate texts are removed.
Classify: Gemini Flash-Lite returns structured JSON with a sentiment and a topic for up to 50 reviews per recommendation group.
Retrieve: reviews are embedded with intfloat/multilingual-e5-small; the 15 most similar to a question are selected.
Answer: Gemini answers in Turkish using only those reviews and cites their numbers.

Topic labels in the notebook are in Turkish: performans (performance), hata (bugs), hikaye (story), oynanış (gameplay), grafik (graphics), fiyat (price), genel (general).

How to run

Open the notebook in Google Colab, run the cells in order and enter your own Gemini API key when prompted.

Limitations
The recommendation label is a proxy, not human-labelled sentiment.
The sample is small and balanced, so it does not reflect overall player satisfaction. Some topics have very few reviews.
RAG answers summarise the retrieved reviews only; they were not formally evaluated.
Tech stack

Python, Google Gemini API, Sentence Transformers, NumPy, pandas, Pydantic, Matplotlib
