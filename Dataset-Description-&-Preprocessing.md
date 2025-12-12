# Contents

[1. Introduction](#1-introduction)

[2. Dataset Descriptions](#2-dataset-descriptions)

* [2.1 Trauma & Topic Classification Datasets](#21-trauma--topic-classification-datasets)

* [2.2 Moderation Datasets](#22-moderation-datasets)

* [2.3 Mood & Emotion Datasets](#23-mood--emotion-datasets)

* [2.4 Trigger Detection Datasets](#24-trigger-detection-datasets)

* [2.5 Recommendation Support Datasets](#25-recommendation-support-datasets)

[3. Preprocessing](#3-preprocessing)

[References](#References)

# 1. Introduction

In ML and AI projects, choosing and using suitable datasets is very important. Datasets allow for the models used to provide accurate results and learn patterns efficiently. In this section, we talked about the datasets that we aim to use for various purposes in our project, and also for fine-tuning if necessary.

# 2. Dataset Descriptions

## 2.1 Trauma & Topic Classification Datasets

We are planning to use trauma-related topic classification to enhance our system’s ability to understand emotionally intense or stressful experiences expressed by users. Since the goal of our project is to support emotional well-being, it is essential to detect when users mention stress, anxiety, personal struggles, or traumatic events. For this purpose, we selected a dataset specifically designed for psychological stress and trauma-related text classification.Here are some datasets that we have found:

* Sentiment Analysis for Mental Health [1]

## 2.2 Moderation Datasets

We are planning to use content-moderation datasets to enhance our system’s ability to detect inappropriate, harmful, or abusive user messages. This fine-tuning will enable our model to accurately identify categories such as offensive language, violent threats. Detecting these forms of misconduct is essential for enforcing community guidelines, preventing harmful interactions, and maintaining a safe and respectful environment. Here is the dataset that we have found:

* jigsaw-toxic-comment-classification-challenge [2]

## 2.3 Mood & Emotion Datasets

We are planning to use related datasets to improve our system’s ability to understand the user’s daily mood and emotions through the way they interact with the chatbot. This will enable the system to recommend activities based on users’ thoughts and feelings.

* GoEmotions [3]

* dair-ai/emotion [4]

## 2.4 Trigger Detection Datasets

We are planning to use trigger-detection datasets to improve our system’s ability to recognize emotionally sensitive or potentially harmful expressions. This fine-tuning will ensure that our model can detect early signs of stress, depressive language, crisis-related phrases, and other psychological risk indicators. Identifying these triggers is essential for providing supportive responses, personalized warnings, and a safer user experience. Here is the dataset that we have found:

* Suicide Watch Dataset [5]

## 2.5 Recommendation Support Datasets

We are planning to use event-recommendation datasets to improve our system’s recommendation generation functionality. This fine-tuning will ensure that our model can make choices based on user preferences and mood, activity preferences. Here are some datasets that we have found:

* Movie Recommendation System [6]

* Top 10000 Songs on Spotify 1950-Now [7]

* Amazon Books Reviews [8]

* Gym Exercise Dataset [9]

# 3. Preprocessing

Our datasets only consist of text data so for preprocessing we will be applying some common text preprocessing steps in order to make our data more usable. Due to the diverse types and categories of datasets we have for our project, not all the preprocessing techniques will be used on the entirety of the data.

* Case Normalization: Converting the text in the data to lowercase.

* Punctuation Normalization: Removing punctuation marks from the text.


```

import re

import string

from bs4 import BeautifulSoup


def clean_text(text):

    text = text.lower()  # Lowercase

    text = text.translate(str.maketrans('', '', string.punctuation))  # Remove punctuation

    text = re.sub(r'\W', ' ', text)  # Remove special characters

    return text

```


* Number Transformation: Numbers in the text will be replaced with their text equivalent (e.g. 8 -> eight).

* Tokenization: separating text into parts (words or phrases). 


```

from nltk.tokenize import word_tokenize

import nltk

nltk.download('punkt_tab')


tokenized_corpus = [word_tokenize(doc) for doc in cleaned_corpus]

```


* Stop-word Removal: Removing common filler words that don’t add to the meaning.


```

from nltk.corpus import stopwords

nltk.download('stopwords')


stop_words = set(stopwords.words('english'))

filtered_corpus = [[word for word in doc if word not in stop_words] for doc in tokenized_corpus]

```


* Lemmatization: Turning words into their base form (e.g. talking -> talk).


```

from nltk.stem import WordNetLemmatizer

nltk.download('wordnet')


lemmatizer = WordNetLemmatizer()


lemmatized_corpus = [[lemmatizer.lemmatize(word) for word in doc] for doc in filtered_corpus]

```


* Noise Removal: Removing non-text elements like emojis and links. [10] [11]

# References


[1] S. Sarkar, “Sentiment Analysis for Mental Health,” www.kaggle.com. 
https://www.kaggle.com/datasets/suchintikasarkar/sentiment-analysis-for-mental-health/data [Accessed December 7th, 2025].

[2]  J. Peller,	“jigsaw-toxic-comment-classification-challenge,”  www.kaggle.com.

https://www.kaggle.com/datasets/julian3833/jigsaw-toxic-comment-classification-challenge?select=test_labels.csv   [Accessed December 7th, 2025].

[3] D. Chanda, “GoEmotions,” Kaggle.com, 2021. https://www.kaggle.com/datasets/debarshichanda/goemotions [Accessed December 7th, 2025]

‌[4] “dair-ai/emotion Datasets at Hugging Face,” huggingface.co, Mar. 23, 2023. https://huggingface.co/datasets/dair-ai/emotion [Accessed December 7th, 2025].

[5] N. Komati, “Suicide Watch Dataset,” www.kaggle.com.

https://www.kaggle.com/datasets/nikhileswarkomati/suicide-watch [Accessed December 7th, 2025].


[6] M. Parashar, “Movie Recommendation System,” www.kaggle.com, 2025. https://www.kaggle.com/datasets/parasharmanas/movie-recommendation-system/data [Accessed December 7th, 2025].


[7] J. Arvidsson, “Top 10000 Songs on Spotify 1950-Now,” www.kaggle.com. https://www.kaggle.com/datasets/joebeachcapital/top-10000-spotify-songs-1960-now/data [Accessed December 7th, 2025].


[8] M. Bekheet, “Amazon Books Reviews,” www.kaggle.com. https://www.kaggle.com/datasets/mohamedbakhet/amazon-books-reviews [Accessed December 7th, 2025].


[9] N. Pandit, “Gym Exercise Dataset,” www.kaggle.com. https://www.kaggle.com/datasets/niharika41298/gym-exercise-data [Accessed Dec. 07, 2025].


‌[10] N. V. Otten, “How To Use Text Normalization Techniques In NLP With Python [9 Ways],” Spot Intelligence, Jan. 25, 2023. https://spotintelligence.com/2023/01/25/text-normalization-techniques-nlp/ [Accessed December 7th, 2025].	

[11] GeeksforGeeks, “Text Preprocessing in NLP,” GeeksforGeeks, Jun. 11, 2024. https://www.geeksforgeeks.org/nlp/text-preprocessing-for-nlp-tasks/ [Accessed December 11th 2025].