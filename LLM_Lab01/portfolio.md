# Portfolio – Lab 1: Sentiment Analysis (Google Colab)

## Task 1 & 2: Data Loading and Preprocessing
I used Google Colab for this lab. I uploaded the `amazon_cells_labelled.txt` dataset to the Colab virtual environment and loaded it using Pandas. For preprocessing, I wrote a custom `clean_text` function using Regular Expressions (`re`) to convert text to lowercase, remove punctuation, and strip extra whitespaces.

**Reflection:** Using Colab made environment setup much faster than setting up a local Python virtual environment. Preprocessing is crucial; without removing punctuation, the vocabulary size becomes massive, and the model learns noise.

## Task 3 & 4: Exploration and Splitting
I explored the data by printing positive/negative examples and finding the top 10 most frequent words. I then split the data into an 80% training set and a 20% testing set using `train_test_split`.

## Task 5 & 6: Vectorization and Model Training
I used `TfidfVectorizer` because it penalizes words that appear too frequently across all documents (like "the", "is"), giving more weight to meaningful words. I trained a Logistic Regression model, which is highly effective for text classification.

## Task 7 & 8: Evaluation and Testing
I evaluated the model using Accuracy, Precision, Recall, and F1-Score. The model achieved an accuracy of approximately **80%**. 
Finally, I tested the model with custom sentences like *"This product is absolutely amazing"* and *"Terrible experience"*. The model accurately predicted the sentiment for these unseen sentences.

*(Evidence: `screenshots/`)*