## Contents

1. [Introduction](#1-introduction)
2. [System Architecture Overview](#2-system-architecture-overview)
3. [App Module](#3-app-module)
4. [Personal Chatbot](#4-personal-chatbot)
5. [Community Chat](#5-community-chat)
6. [Private Chat](#6-private-chat)
7. [Activity Recommendation Module](#7-activity-recommendation-module)
8. [Mood Calendar and Emotion Analysis Module](#8-mood-calendar-and-emotion-analysis-module)
9. [Notification System](#9-notification-system)
10. [Gamification Strategy](#10-gamification-strategy)
11. [Trigger Detection Module](#11-trigger-detection-module)
12. [References](#references)




# 1. Introduction
Our project presents a Social and Emotional Well-being Assistant designed to support users’ emotional awareness, social connection, and daily well-being through a modular and user-centered architecture. The Personal Chatbot serves as the primary interaction interface by providing empathetic and adaptive conversations, while the Community Chat and Private Chat modules enable safe group-based and one-to-one anonymous communication. Personalized support is enhanced through the Activity Recommendation Engine, which suggests suitable activities based on user mood and context, and the Mood Calendar and Emotion Analysis Module, which continuously analyzes emotional states and long-term mood patterns. The Notification System ensures timely reminders and safety-related alerts, whereas the Gamification Strategy promotes sustained engagement through non-competitive rewards. Finally, the Trigger Detection Module monitors emotionally risky expressions and coordinates appropriate supportive or preventive actions, ensuring user safety while respecting privacy and autonomy.


# 2. System Architecture Overview
Our system has a modular architecture that works with the goal of generating empathetic responses and other recommendations by processing natural language input (messages) received from the user. The system consists of eight main modules:
* App Module
* Personal Chatbot
* Community Chat
* Private Chat
* Activity Recommendation Engine
* Mood Calendar and Emotion Analysis Module
* Notification System
* Gamification Strategy
* Trigger Detection Module

# 3. App Module
The mobile application developed within this project serves as the main interaction layer between the user and the system. It is designed as a platform where users can express their emotional states, communicate with other users, and benefit from system-generated recommendations. During the development process, Flutter was used to ensure platform independence and to reach a wider range of users. Android Studio was preferred as the development environment.This approach allows the application to be accessible and functional across different devices. Within the application, users can engage in one-on-one conversations with the personal chatbot, interact with other users through the community chat, conduct private (one-to-one) conversations and record their daily moods using the mood calendar. The application operates in integration with a backend system. The backend service is hosted on the Railway platform through PostgreSQL. 

The mobile application connects to this backend via APIs and transmits user-generated data (such as messages and mood inputs) to the relevant modules. This enables the system to analyze user inputs and generate personalized feedback and recommendations. Additionally, the application is designed with a simple and accessible user interface, allowing all modules to be used from a centralized structure.



# 4. Personal Chatbot

The Personal Chatbot is the main user interaction module of the Social and Emotional Well-being Assistant system. It enables users to communicate through free-text conversations and provides emotionally aware responses based on the user’s expressed feelings and interaction history. The chatbot is designed using Natural Language Processing (NLP) and Machine Learning (ML) techniques to support adaptive and empathetic dialogue generation [1][2].

The primary inputs of this module are free-text user messages and basic profile information collected during initial use, such as age, city, interests, preferred topics, and language. User messages are preprocessed through standard text normalization steps, including tokenization and noise removal, to prepare them for analysis and response generation.

The chatbot follows a hybrid dialogue management approach combining Gemini Generative AI API (for now, Gemini 2.5 Flash LLM) for natural language response generation with rule-based control mechanisms that ensure safe and consistent behavior during conversations. Emotional context information required for response adaptation is obtained through interaction with the Mood Calendar and Emotion Analysis Module.

The main outputs of the Personal Chatbot are emotionally appropriate textual responses and optional activity-related suggestions by interacting with the Activity Recommendation Module. In cases where negative emotional signals are identified, the chatbot adjusts its response tone to provide more supportive feedback and may interact with the Trigger Detection Module when necessary.


# 5. Community Chat
One of the key modules of our system, the community chat allows us to bring together individuals who have similar traumas, issues or experiences by using separate chatrooms for each topic. For real-time bidirectional communication, Socket.IO is used and this way the system ensures reliable and instantaneous message delivery across all active participants. The server for this module is hosted on Railway.

To ensure effective and appropriate categorization, the system utilizes both user inputs and predefined datasets. Users are asked the topic they wish to discuss. The system then compares this input with existing chatroom topics by employing similarity scoring techniques. If no matching topic is found or if a matching chatroom is already full, the system dynamically creates a new chatroom labeled with the relevant topic and directs the user to this room. If a suitable chatroom exists and has sufficient capacity, the user is routed to the existing chatroom. Each time they enter a chatroom, the users are asked to provide a nickname (with a randomizer option if they prefer not to enter one). 

Chatrooms are programmed to be cleared every 24 hours to minimize data persistence and enhance user safety. Content moderation mechanisms continuously monitor the messages to prevent inappropriate conversations between users and they also send signals to the Trigger Detection Module along with the message if extreme or sudden negative emotions are detected from a user.

Additionally, the chatbot collects poll-based inputs from active users to determine suitable time slots for group therapy sessions. Once scheduled, these events are saved into the user’s personal calendar and are also linked to Notification System Module, which generates reminders as the time approaches.

# 6. Private Chat

The Private Chat module is designed to enable more focused one-to-one communication between users who meet within community chatrooms. This feature supports deeper personal interaction while maintaining anonymity .

The Private Chat receives a private conversation as an input. A user sends a private chat request to another participant within the community chat. The system forwards this request to the recipient without revealing any personal or identifying information beyond the selected anonymous nickname. A private chat session is established as an output only if the recipient explicitly accepts the request, ensuring mutual consent.

Once accepted, the system dynamically creates a temporary, isolated chatroom accessible only to the two participants. All interactions within this room display user-defined anonymous nicknames . The private chat remains active as long as at least one user is present. If either participant chooses to leave, the session is automatically terminated and the chatroom is permanently closed to prevent data persistence.

Throughout the private chat session, Trigger Detection Module will be active to identify potentially harmful and risky user expressions.


# 7. Activity Recommendation Module
The Activity Recommendation Module is a suggestion system designed to provide recommendations based on the user's current mood or an activity they might want to do in the future. This module’s primary input is the user’s messages. When a user requests an activity suggestion, the personal chatbot first asks the user if they have a specific activity idea; if they do, the chatbot recommends the user the compatible activities for them. If not, it offers several types of activities to understand what kind of activity they would like to do: a planned social event like going to the theater or an exhibition, or something that can be done at the moment, such as watching a movie, reading a book, meditating, etc.

This component interacts with the Mood Calendar and Emotion Analysis Module, utilizing the user's tracked energy and emotional states as data inputs to filter for the most suitable activities. If the user wants an activity that is to be done at the moment, the system matches their current mood against content databases to find the right activity. If a future activity plan is requested, suitable events are offered using the mood calendar and other known information about the person, taking into account the budget, availability, number and type of people who will be present. It then outputs a list of options with short information about the events. After the user picks one, the system either provides a direct link or adds the event to the calendar and a confirmation message is sent to the user’s side using the Notification System Module. 


# 8. Mood Calendar and Emotion Analysis Module
The Mood Calendar and Emotion Analysis Module is designed to track, analyze, and visualize a user's emotional state through a combination of manual inputs and real-time monitoring. At the end of each day, users are prompted to input their mood, with the option to specify its intensity, add relevant tags, and write short notes about their day. This data is stored in a database and visualized through a color-coded calendar, enabling users to review past records, track emotional changes over time, and access weekly and monthly summaries, day-based distributions, and streak information.

In addition to daily mood entries, the user's conversations with the personal chatbot throughout the day are analyzed via a Natural Language Processing (NLP) pipeline to detect real-time emotional states. The system first filters out low-importance messages that do not carry any emotional meaning (e.g., "yes", "no", "I agree"). For the core emotion analysis task, we developed an AI model based on the “emotion_tr_bert” pretrained model, which is specifically designed for the Turkish language. This model was trained using a comprehensive dataset (“duygular.csv”) containing Turkish sentences and their corresponding emotion labels. Through this architecture, the emotional state of the text inputted by the user is classified in real time, and the analyzed emotion labels are stored in the database.

Through these features, users can understand their emotional patterns better and increase self-awareness. Additionally, this module supplies data to other system components, contributing to more personalized recommendations.



# 9. Notification System

The Notification System Module helps users stay organized, motivated, and supported by sending timely and meaningful notifications. The system works in two main parts: calendar reminders and trusted contact notifications.

When a user inputs an activity, the system saves the activity’s date and time in the user’s calendar. The Notification System Module receives the input from the calendar then outputs notification messages to the user at fixed times, such as one week, three days, and one day before the activity. These reminders help users remember their plans and prepare in advance. Once the activity time has passed, the system stops sending reminders.
Past activities are not deleted from the calendar. Notification System Module receives them as inputs and outputs friendly and motivational messages, such as reminders of activities user completed in the past. This helps create a sense of continuity and positive reflection.

The system also includes an optional trusted contact notification feature. During setup, Personal Chatbot inputs from the user to choose a person to be informed in difficult situations. If the Trigger Detection Module notices repeated risky or concerning messages, the Personal Chatbot first asks the user for permission. If the user agrees, the Notification System inputs trusted contact information from the database and outputs a short notification message  to the trusted contact. This message does not include private details and only serves as a general support alert.

Users can turn this feature on or off at any time. Overall, the Notification System provides helpful reminders and safety-focused alerts while respecting user privacy and control.


# 10. Gamification Strategy

The Gamification Strategy Module is designed to increase user engagement and support consistent system usage through simple reward-based mechanisms. It focuses on reinforcing positive user behaviors related to emotional awareness, social interaction, and platform usage while providing motivation for continued participation.

Users earn badges by completing predefined actions such as regular mood entry or active participation in community chats. These badges reflect individual progress rather than competition and are displayed on the user 
profile.

Through this approach, the module encourages regular interaction with the system, supports habit formation, and promotes sustained user engagement and motivation over time.


# 11. Trigger Detection Module

The Trigger Detection Module is responsible for detecting emotionally risky or potentially harmful user expressions within the system. It analyzes messages from community, and private chats and Mood Calendar and Emotion Analysis Module using NLP-based risk classification methods. In addition to real-time message analysis, the module also considers previously identified user triggers derived from historical data, such as prolonged stress patterns, recurring emotional states, or sensitivity to specific environments or content types.

Each message is assigned a risk level (low, medium, or high). When a risky expression is detected, the system adapts its response strategy accordingly. Low and medium risk situations result in more empathetic and supportive responses from the Personal Chatbot, while high-risk cases activate intervention mechanisms that may include offering support resources or coping suggestions, subject to user consent.

In community environments, the module supports moderation by enabling warnings, message blocking, or temporary restrictions when required to protect other users. With user consent, repeated high-risk situations may also trigger a signal to the Notification System to send notifications to a trusted contact, ensuring user safety while maintaining privacy and user control.


# References

[1] Jurafsky, D., & Martin, J. H. (2023). *Speech and Language Processing* (3rd ed.).  
https://web.stanford.edu/~jurafsky/slp3/

[2] Devlin, J., Chang, M. W., Lee, K., & Toutanova, K. (2019).  
*BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding*.  
https://arxiv.org/abs/1810.04805
