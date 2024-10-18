## Main Features
* Real-time ASL recognition via phone camera.
* Daily sign lessons.
* Profile tracking and progress monitoring.
* Interactive exercises and friend challenges.
## Technologies Used
* Firebase: User authentication and data storage.
* Mediapipe: Hand landmark detection.
* RandomForestClassifier: ASL recognition.
## Features and Architecture
* ASL Recognition Pipeline
* Mediapipe: Used for extracting hand landmarks.
* RandomForestClassifier (RFC): Recognizes ASL signs using pre-trained model.
* Model Loading: The RFC model is loaded locally for fast real-time classification.
## Key Decisions
* Model Choice: Chose RandomForestClassifier for its high accuracy (99%) and mobile efficiency.
* Figma Design: Revised the Figma design to be more concise and simple.
* CI Update: Changed the Continuous Integration (CI) system for better workflow management.
* Firebase Integration: Selected Firebase for handling user authentication and data storage.
* Camera Access: Integrated CameraX API for smooth camera usage and real-time video processing.
* Meeting Schedule: Agreed to meet at least a week before Friday meetings with the TA’s.
* Language Expansion: Initial focus on ASL with plans to expand to British Sign Language (BSL) and French Sign Language (LSF).
## Architecture Diagram
The Signify App Architecture consists of two main layers: the UI Layer and the Data Layer.

UI Layer:
This layer is responsible for the visual and interactive components that users engage with. It includes several sections that correspond to different features of the app:

Home: The main screen that likely provides an overview or quick access to the app's key features.
Profile: A screen where users can manage personal information.
Challenge: Includes both the option to create a new challenge and view challenge history.
Quest: Another feature tied to user challenges, perhaps focusing on longer or more complex tasks.
Exercise/Practice: An area where users can practice skills related to the app’s core functionality, such as hand recognition for ASL.
Friends: A social component where users can manage connections with others.
Settings: Where users can adjust preferences, app behavior, or manage account settings.
Statistics: Likely provides performance data related to user activities such as challenges and quests.
Data Layer:
This layer handles the app's underlying data structure and logic. Key components include:

HandLandMarks Position: Likely responsible for processing and storing hand position data, which is a core part of the app’s hand gesture recognition functionality.
Challenge Data: Manages data related to user challenges.
Friends Data: Manages social connections and associated interactions.
Transition: Refers to the state changes or navigation between different screens or activities within the app.
This architecture shows a clear separation between the visual elements (UI Layer) and the data management (Data Layer), which ensures modularity and better maintainability of the codebase.
Here you can fin the diagram : [signify-diagram.pdf](https://github.com/user-attachments/files/17415594/signify-diagram.pdf) .
## APK link : 
 The link of the APK is [**here**](https://i.diawi.com/BL9pPk)
## Team retro
🔗 [**Team retro**](https://docs.google.com/spreadsheets/d/1ANcxsOrdSIAQU0Zh9hFACNy-XZQDLGGop1e7Ds4Z0G4/edit?usp=sharing)
## Standup minutes retro
🔗 [**Standup minutes retro**](https://docs.google.com/spreadsheets/d/10NsTbiJ8bHRDkHJrSPNhKTaIdseSmw5dOdmblQp5Ffw/edit?gid=0#gid=0)

## Individual retros 
### Yahya Skalli's Retrospective  
🔗 [**Individual Retro**](https://docs.google.com/spreadsheets/d/1d9GuM0n4njCy0uYUuPyIJdp1Q_ilcfBkckkA7kanZZg/edit?gid=0#gid=0)  

### Ziyad Baghouri's Retrospective
🔗 [**Individual Retro**](https://docs.google.com/spreadsheets/d/1-DWZfKWAeuiY2X5QHKghI1FRHsedKoM80a5gbOAeWjs/edit?usp=sharing)

### Nada Ezziti's Retrospective
🔗 [**Individual Retro**](https://docs.google.com/spreadsheets/d/1FSH9dtTZ4Uz983k1q1e6GCQFp3s3MjpddGCPVfz8OoE/edit?gid=1879341638#gid=1879341638)

### Samy Messouak's Retrospective
🔗 [**Individual Retro**](https://docs.google.com/spreadsheets/d/1n3zevCWiqs-fgFtgCZ62NP2Y6jsHaU5nesw4J9fs8NE/edit?usp=sharing)

### Nassim Bensalah's Retrospective
🔗 [**Individual Retro**](https://docs.google.com/spreadsheets/d/1nGsM0XjUudc_yqf5buEPGmSGGBlgFYGE5PdJILoYNWU/edit?gid=0#gid=0)

### Thomas Pont's Retrospective
🔗 [**Individual Retro**](https://docs.google.com/spreadsheets/d/1FSH9dtTZ4Uz983k1q1e6GCQFp3s3MjpddGCPVfz8OoE/edit?gid=1879341638#gid=1879341638)

### Ghulam Rrustemi's Retrospective
🔗 [**Individual Retro**](https://docs.google.com/spreadsheets/d/1GjbZN53cBXaIP07YfV-mdOj5zea9XN60ES7N1rZQ6hI/edit?usp=sharing)