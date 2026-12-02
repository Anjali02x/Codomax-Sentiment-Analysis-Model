# Codomax-Sentiment-Analysis-Model
# Amazon Product Review Sentiment Analysis

My Week 3 internship project: a machine learning model that reads an Amazon product review and decides whether it's positive or negative.

## What I did
I used 20,000 real Amazon reviews (a nicely balanced mix: about 10,000 positive and 9,700 negative). I joined each review's title and text, cleaned it up, and turned the words into numbers with `CountVectorizer`. Then I split the data 80/20 and trained a Logistic Regression model with Scikit-learn.

## Results
| Approach | Accuracy | F1-score |
<img width="1551" height="422" alt="Capture" src="https://github.com/user-attachments/assets/40c70a6f-b872-4c3c-aafe-e0b363896375" />

| Single words | 0.855 | 0.860 |
<img width="563" height="124" alt="Capture1" src="https://github.com/user-attachments/assets/c82f1789-c5e3-42e7-aaef-635173beabed" />

| Word pairs + stop words removed | 0.844 | 0.849 |
<img width="880" height="80" alt="Capture2" src="https://github.com/user-attachments/assets/05544780-7733-44bf-b4bd-a8fef1cc9f7a" />


Plain single words did slightly better than the fancier setup, which surprised me.

## What I learned
My model labelled "not bad at all" as negative. The reason is that removing English stop words also removes the word "not", so the model never sees the negation. This was the best lesson of the project: a small preprocessing choice can quietly change what the model understands.

## Limitations
- The model counts words and doesn't understand context or sarcasm
- It only handles clear positive/negative reviews, with no neutral class

## Tools
Python, Google Colab, Pandas, NumPy, Scikit-learn

## How to run
1. Open `Untitled-8.ipynb` in Google Colab
2. Run the cells from top to bottom
3. Try your own reviews in the last cell

## Ideas for next time
TF-IDF instead of raw word counts, and keeping negation words like "not".
