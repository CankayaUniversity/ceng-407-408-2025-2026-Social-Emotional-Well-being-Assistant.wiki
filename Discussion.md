# Contents
* [1. Introduction](#1-introduction)
* [2. Emotion Detection & Classification](#2-emotion-detection--classification)
* [3. Recommendation System](#3-recommendation-system)
* [4. AI Chat Integration](#4-ai-chat-integration)
* [5. Community Chatroom Functionality](#5-community-chatroom-functionality)
* [6. Conclusion](#6-conclusion)

# 1. Introduction
The Social-Emotional Well-being Assistant is designed as a comprehensive system that aims to support users in managing their emotional states through technology. In recent years, the increasing use of digital platforms has created new opportunities for developing tools that can monitor, analyze, and respond to users’ emotional needs in real time. Our project leverages these opportunities by combining emotion detection, recommendation systems, AI-driven chat interaction, and community-based communication into a single integrated mobile application.

The primary objective of the system is to help users better understand their emotions and provide appropriate guidance or content based on their current emotional state. The system achieves this by first analyzing user input through an emotion detection module, which identifies dominant emotional signals. Based on this analysis, the system generates personalized recommendations such as movies, books, and potentially other content types. Additionally, users can interact with an AI chatbot for immediate support or join community chatrooms to share their experiences with others who may have similar emotional states.

One of the key design principles of the system is modularity. Each component, including emotion analysis, recommendation generation, AI chat, and community interaction, operates as an independent module while being connected through a centralized backend infrastructure. This approach ensures scalability, maintainability, and flexibility for future improvements.

Overall, the Social-Emotional Well-being Assistant aims to bridge the gap between emotional awareness and actionable support by providing users with personalized, accessible, and interactive tools that enhance their overall well-being.


# 2. Emotion Detection & Classification


We built the Emotion Detection and Classification module so that it helps to track, analyze, and show the user's emotional states using both manual inputs and live tracking. For manual tracking, we allow users to log their mood at the end of each day, choose how strong the feeling is, add tags, and write short notes. We store this data in our database and show it on a color-coded Mood Calendar. Through this feature, we help users look at their past records and see how their feelings change over time. In the end, this helps users understand their own emotions better.


For live tracking, we created a Natural Language Processing system that reads the user's chat messages. We used the "emotion_tr_bert" model, which is made for the Turkish language. We trained it using a large dataset ("duygular.csv") full of Turkish sentences and their emotion tags. We store the detected emotions in the database and use them to change the tone of the AI chatbot's answers. We also use these emotions to update the mapping scores in the Recommendation System module.


Even though our module successfully finds basic emotions and works well with the AI chat and recommendation parts, we faced some problems during development and training. The hardest part was finding a comprehensive and useful Turkish dataset for emotion detection. Because most of the high-quality datasets are in English, it was challenging for us to find enough Turkish data that shows deep and complex feelings. Since we did not have enough native training data, the model sometimes has a hard time understanding very complex feelings in the AI chat.


To address this issue and enhance the overall accuracy of the emotion detection functionality, our primary proposed solution for future work involves significantly improving and expanding our current dataset. We plan to collect a wider variety of chat data and update our current emotion tags to cover more specific human feelings. By adding different Turkish sentence structures and daily spoken language to the dataset, we aim to train a more robust model. This will ensure that the detected emotions passed to the AI chat integration and the Recommendation System are as accurate as possible, ultimately providing higher quality and more personalized support to the user.


# 3. Recommendation System


We developed our recommendation system using an emotion-based filtering approach. We map detected emotions to the content genres by assigning weights to each genre. For example, the “Joy” emotion receives higher weights for animated films while “Curiosity” emotion receives higher weights for educational and narrative-driven books. The system implements a scoring formula that combines genre weight with user’s favourites metrics: total_weight * (1 + rating_mean / 5.0) * rating_count_factor. 


We tested the system across two main scenarios: baseline recommendations without user favorites data, and personalized recommendations with user favorites data. For the “Joy” emotion with movies, results showed improvement when user favorites were used. Without user favorites data, the top recommendation was “Enchanted (2007)” with a score of 9.50. With user favorites data, the same movie achieved a higher score of 12.04. For the “Curiosity" emotion with books, results were more consistent. For both scenarios (with user favorites data and without it), The Princess Bride and The Hitchhiker's Guide to the Galaxy maintain high rankings.


The testing showed us that while the system works effectively for movie recommendations, book recommendations show minimal variance in scores. This suggests that the emotion-to-genre weight mappings may require refinement. To address this issue, we are thinking about expanding our emotion-genre mappings with more granular relationships. This can also involve developing our emotion analysis module in parallel, too. By developing both the emotion analysis module and the emotion-to-genre mappings together, we can ensure that detected emotions are accurately matched to the most appropriate recommendations.


Additionally, we are also thinking about enriching the recommendation options beyond just movies and books. The current system could be extended to include music playlists or podcasts and interactive activities. For example; during periods of anxiety, the system could recommend calming music playlists or meditation podcasts, while during happy emotional states, it could suggest up-beat songs or creative projects. This diversification would provide users with more varied options for emotional support and engagement.


# 4. AI Chat Integration


We designed AI integration to be more than just a simple chat interface. It includes emotional awareness, context understanding, and safety features. The system uses a hybrid structure that combines a generative AI model with rule-based components. We used the Gemini 2.5 Flash model and defined its role as a “supportive well-being assistant.” The model is guided to respond in an empathetic and calm way, avoid making medical diagnoses, and suggest professional help when needed.


The system does not only focus on the user’s current message but also considers recent emotional information to keep the conversation meaningful. User messages are analyzed in the background via the emotion detection model we have trained to detect the main emotion, and this data is sent to the AI. This helps the AI give responses that match the user’s mood and makes the interaction more personalized and consistent.


The system also checks user messages to detect different risk levels: low, medium, and high. If a high-risk situation is detected, the system provides safety guidance and asks for confirmation to contact a trusted person defined by the user. This makes the system not only supportive but also protective.


We tested the AI chat integration under different scenarios to evaluate response quality and system behavior. In our tests, the AI was able to generate correct, meaningful, and context-aware responses.The connection between emotion analysis and AI responses worked consistently, and the system was able to maintain conversation flow.
However, during longer usage, we encountered a limitation with the Gemini cloud model. After a certain point, the system stopped receiving responses due to token limitations, which affected the continuity of the chat. To address this issue, we are considering using a local model as an alternative solution to reduce dependency on external services.
We also observed that the risk detection system is not always sufficient. In some cases, the analyzed risk levels from user messages are not accurate enough, and certain risky patterns may not be detected properly. As a next step, we plan to improve the trigger detection algorithm to make it more reliable and sensitive.


# 5. Community Chatroom Functionality


We designed the community chatroom to have a room based structure. Initially the open rooms are provided to the user as a list with a search/filter feature to find specific ones. We also added the option of creating chatrooms in case a user cannot find a room for a certain topic. Rooms can be joined with anonymous names or real ones based on user preference, this feature supports privacy and allows users to feel more comfortable and safe while talking about possibly triggering topics. Specific rooms can be joined and left at any time. We used REST APIs for room/message history and Socket.IO for live chat.


We decided to allow the user to simultaneously join many rooms so they can talk about any topic they want in the related rooms. Each room has its membership status (none, joined, left) this allows us to keep room behaviour in check despite app restarts, reconnects, etc. Persistence is implemented with SharedPreferences, we store it based on user id to prevent cross-account leakage on the same device.


We tested many different scenarios for the community chatroom. We created rooms and tested joining/leaving them. The app successfully handled these situations and rooms were visible and joinable for all users. We tested persistence in the joined rooms, the app successfully stored the room joın states between restarts.  For the next test we used multiple clients and successfully sent/received messages live. The app was also able to successfully reconnect to the room after network interruption and pulled missed messages. We tested the notification feature and found that notifications for messages sent were only when reopening the app. During testing we also noticed that offline message syncing only happens in the room selection hub and not while in the rooms.


A key limitation we found is that message notifications are not delivered in real time while the app is closed, and they only get sent after reopening, this reduces the immediacy of the apps chat system. Although room creation, join/leave, persistence, live messaging, and reconnection worked well, the notification flow needs to be improved. As a next step, we plan to add working real-time background notifications to improve awareness of missed activity. The limitation of offline messages not updating while in the room is another limitation. We plan to fix this by refining our refresh logic to ensure messages are synced while on any screen.


# 6. Conclusion


In this project, we developed a Social-Emotional Well-being Assistant that integrates multiple technologies to provide users with emotional support through a unified platform. The system combines emotion detection, personalized recommendation generation, AI-based conversational support, and community interaction to address different aspects of user well-being.


The results demonstrate that the system is capable of generating meaningful recommendations, particularly in the context of movie suggestions, where personalization significantly improves the quality of outputs. While book recommendations showed less variation, this highlighted areas for improvement, particularly in refining emotion-to-genre mappings and enhancing the underlying emotion analysis process. These observations provide valuable insights for future development.From a system design perspective, the modular architecture proved effective in integrating multiple independent components while maintaining flexibility. The use of API-based communication allowed different modules to interact seamlessly without tight coupling, which is critical for scalability and future extensions. 


For future work, several improvements can be considered. Enhancing the emotion detection accuracy, expanding recommendation categories (such as music, podcasts, and activities), and improving personalization strategies would further increase the system’s effectiveness. Additionally, strengthening community interaction features and real-time communication capabilities could improve user engagement and support.


In conclusion, the project successfully demonstrates how combining emotion-aware technologies with interactive systems can create a meaningful tool for supporting users’ emotional well-being. With further refinement and expansion, the system has the potential to become a more comprehensive and impactful digital assistant.
