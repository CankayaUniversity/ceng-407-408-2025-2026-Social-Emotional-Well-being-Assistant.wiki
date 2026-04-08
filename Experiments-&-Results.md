## 7. Challenges & Solutions

During the development and integration of the Social-Emotional Well-being Assistant, several technical and design-related challenges were encountered. Since the system consists of multiple interconnected modules such as the mobile application, mood tracking infrastructure, emotion analysis, chatbot integration, and communication systems, ensuring stable interaction between these components required iterative problem solving.

### Challenge 1: Integration of Multiple Independent Modules

**Problem:**  
The project includes multiple independent modules such as the personal chatbot, mood calendar, emotion analysis, and chat-based communication systems. Integrating these modules into a single mobile application created complexity in data flow and system coordination.

**Impact:**  
High

**Solution Implemented:**  
A centralized Flutter-based application structure was used, and all components were connected through API-based communication. This allowed modules to function independently while exchanging data through well-defined backend endpoints.

**Result:**  
The system became more modular, scalable, and easier to maintain. Integration between modules was successfully achieved without tightly coupling the components.

### Challenge 2: Emotion Detection in Turkish Text

**Problem:**  
Accurately detecting emotions from user-generated Turkish text was challenging due to ambiguity, short inputs, and contextual variations. Additionally, most pretrained models are not fully optimized for Turkish emotional understanding.

**Impact:**  
High

**Solution Implemented:**  
The system utilizes the pretrained emotion_tr_bert model supported by a Turkish labeled dataset. A preprocessing step was added to filter out low-information inputs (e.g., short confirmations) before analysis.

**Result:**  
Emotion detection became more reliable and context-aware, improving both mood tracking and personalized system responses.

### Challenge 3: Mood Data Structuring and Visualization

**Problem:**  
Transforming subjective daily mood inputs into meaningful and analyzable data was difficult due to inconsistent user input patterns and varying emotional intensity.

**Impact:**  
Medium

**Solution Implemented:**  
A structured mood calendar system was implemented, allowing users to input mood, intensity, tags, and notes. This data was visualized using a color-coded calendar with weekly and monthly summaries.

**Result:**  
Users are able to track emotional patterns over time more clearly, increasing self-awareness and improving the usefulness of the system.

### Challenge 4: Backend Communication and Data Consistency

**Problem:**  
The system relies on backend communication for storing and retrieving user data. Inconsistent API structures or deployment issues could disrupt application functionality.

**Impact:**  
High

**Solution Implemented:**  
Backend services were deployed on Railway with PostgreSQL integration. The application communicates with the backend using structured API requests, ensuring consistent data exchange.

**Result:**  
Data flow between frontend and backend became more stable, improving reliability across all modules.

### Challenge 5: User Experience in a Sensitive Domain

**Problem:**  
Designing an emotionally supportive system without overwhelming or intruding on the user experience was a key challenge.

**Impact:**  
Medium

**Solution Implemented:**  
A simple and user-friendly interface was designed. Features such as notifications, recommendations, and trigger-based actions were implemented with user consent and privacy in mind.

**Result:**  
The system provides a supportive experience while maintaining user trust, privacy, and usability.