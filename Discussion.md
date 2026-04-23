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




# 3. Recommendation System


We developed our recommendation system using an emotion-based filtering approach. We map detected emotions to the content genres by assigning weights to each genre. For example, the “Joy” emotion receives higher weights for animated films while “Curiosity” emotion receives higher weights for educational and narrative-driven books. The system implements a scoring formula that combines genre weight with user’s favourites metrics: total_weight * (1 + rating_mean / 5.0) * rating_count_factor. 


We tested the system across two main scenarios: baseline recommendations without user favorites data, and personalized recommendations with user favorites data. For the “Joy” emotion with movies, results showed improvement when user favorites were used. Without user favorites data, the top recommendation was “Enchanted (2007)” with a score of 9.50. With user favorites data, the same movie achieved a higher score of 12.04. For the “Curiosity" emotion with books, results were more consistent. For both scenarios (with user favorites data and without it), The Princess Bride and The Hitchhiker's Guide to the Galaxy maintain high rankings.


The testing showed us that while the system works effectively for movie recommendations, book recommendations show minimal variance in scores. This suggests that the emotion-to-genre weight mappings may require refinement. To address this issue, we are thinking about expanding our emotion-genre mappings with more granular relationships. This can also involve developing our emotion analysis module in parallel, too. By developing both the emotion analysis module and the emotion-to-genre mappings together, we can ensure that detected emotions are accurately matched to the most appropriate recommendations.


Additionally, we are also thinking about enriching the recommendation options beyond just movies and books. The current system could be extended to include music playlists or podcasts and interactive activities. For example; during periods of anxiety, the system could recommend calming music playlists or meditation podcasts, while during happy emotional states, it could suggest up-beat songs or creative projects. This diversification would provide users with more varied options for emotional support and engagement.
