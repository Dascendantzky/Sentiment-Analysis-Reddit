# Reddit Text Analysis: Depression vs Happy Posts

Exploring how language differs between posts from depression-related and happy subreddits.

## Approach
- Collect posts with PRAW
- Clean text (emoji removal, stopwords, preprocessing)
- Word clouds, word frequency and TF-IDF
- Topic modelling with LDA (6 topics)
- Cosine similarity between documents

## Files
- `sentiment_clustering.ipynb`: preprocessing and analysis of a larger dataset (not included in the repo)

## Setup
Supply Reddit API credentials through environment variables. Never commit them.

## Note
Subreddit membership is not a diagnosis, and these results should not be used to assess individuals.
