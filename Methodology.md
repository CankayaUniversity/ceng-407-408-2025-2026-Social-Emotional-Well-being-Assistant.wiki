# Contents
* [1. Introduction](#1-introduction)
* [2. System Architecture Overview](#2-system-architecture-overview)
* [3. Personal Chatbot](#3-personal-chatbot)
* [4. Community Chatbot](#4-community-chatbot)
* [5. Private Chat](#5-private-chat)
* [6. Activity Recommendation Engine](#6-activity-recommendation-engine)
* [7. Mood Calendar and Emotion Analysis
Module](#7-mood-calendar-and-emotion-analysis-module)
* [8. Notification System](#8-notification-system)
* [9. Gamification Strategy](#9-gamification-strategy)
* [10. Trigger Detection Module](#10-trigger-detection-module)
* [References](#References)


## 1. Introduction
Our project presents a Social and Emotional Well-being Assistant designed to support users’ emotional awareness, social connection, and daily well-being through a modular and user-centered architecture. The Personal Chatbot serves as the primary interaction interface by providing empathetic and adaptive conversations, while the Community Chat and Private Chat modules enable safe group-based and one-to-one anonymous communication. Personalized support is enhanced through the Activity Recommendation Engine, which suggests suitable activities based on user mood and context, and the Mood Calendar and Emotion Analysis Module, which continuously analyzes emotional states and long-term mood patterns. The Notification System ensures timely reminders and safety-related alerts, whereas the Gamification Strategy promotes sustained engagement through non-competitive rewards. Finally, the Trigger Detection Module monitors emotionally risky expressions and coordinates appropriate supportive or preventive actions, ensuring user safety while respecting privacy and autonomy.





## 3. Personal Chatbot

The Personal Chatbot is the main user interaction module of the Social and Emotional Well-being Assistant system. It enables users to communicate through free-text conversations and provides emotionally aware responses based on the user’s expressed feelings and interaction history. The chatbot is designed using Natural Language Processing (NLP) and Machine Learning (ML) techniques to support adaptive and empathetic dialogue generation [1][2].

The primary inputs of this module are free-text user messages and basic profile information collected during initial use, such as age, city, interests, preferred topics, and language. User messages are preprocessed through standard text normalization steps, including tokenization and noise removal, to prepare them for analysis and response generation.

The chatbot follows a hybrid dialogue management approach, where Large Language Models (LLMs) are intended to be used for natural language response generation, while rule-based control mechanisms ensure safe and consistent behavior during conversations. Emotional context information required for response adaptation is obtained through interaction with the Mood Calendar and Emotion Analysis Module.

The main outputs of the Personal Chatbot are emotionally appropriate textual responses and optional activity-related suggestions by interacting with the Activity Recommendation Module. In cases where negative emotional signals are identified, the chatbot adjusts its response tone to provide more supportive feedback and may interact with the Trigger Detection Module when necessary.

## 9. Gamification Strategy

The Gamification Strategy Module is designed to increase user engagement and support consistent system usage through simple reward-based mechanisms. It focuses on reinforcing positive user behaviors related to emotional awareness, social interaction, and platform usage while providing motivation for continued participation.

Users earn badges by completing predefined actions such as regular mood entry or active participation in community chats. These badges reflect individual progress rather than competition and are displayed on the user 
profile.

Through this approach, the module encourages regular interaction with the system, supports habit formation, and promotes sustained user engagement and motivation over time.

## 10. Trigger Detection Module

The Trigger Detection Module is responsible for detecting emotionally risky or potentially harmful user expressions within the system. It analyzes messages from community, and private chats and Mood Calendar and Emotion Analysis Module using NLP-based risk classification methods. In addition to real-time message analysis, the module also considers previously identified user triggers derived from historical data, such as prolonged stress patterns, recurring emotional states, or sensitivity to specific environments or content types.

Each message is assigned a risk level (low, medium, or high). When a risky expression is detected, the system adapts its response strategy accordingly. Low and medium risk situations result in more empathetic and supportive responses from the Personal Chatbot, while high-risk cases activate intervention mechanisms that may include offering support resources or coping suggestions, subject to user consent.

In community environments, the module supports moderation by enabling warnings, message blocking, or temporary restrictions when required to protect other users. With user consent, repeated high-risk situations may also trigger a signal to the Notification System to send notifications to a trusted contact, ensuring user safety while maintaining privacy and user control.


## References

[1] Jurafsky, D., & Martin, J. H. (2023). *Speech and Language Processing* (3rd ed.).  
https://web.stanford.edu/~jurafsky/slp3/

[2] Devlin, J., Chang, M. W., Lee, K., & Toutanova, K. (2019).  
*BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding*.  
https://arxiv.org/abs/1810.04805
