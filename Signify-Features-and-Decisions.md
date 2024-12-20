## Signify

Signify is an interactive and social learning app, that aims to teach American Sign Language fingerspelling to its users. The app focuses on teaching users the sign language gesture for each letter of the american alphabet.

## Features

Here's a list of the main features of the Signify app.

### Practice

* Real-time ASL recognition via phone camera.
* Daily quest videos on learning a word.
* ASL letter dictionary with tips and images.
* Fingerspelling exercises with live feedback and varying difficulties.
* Multiple choice quizzes that test gesture knowledge.

### Account

* Progress saving through Google authentication.
* Personal statistics on user achievements.
* Unauthenticated mode with limited features.

### Social

* Friends system with friend requests and unfriending.
* Challenges to compete on exercises with friends.
* Personalizable username and profile picture.
* Feedback for for the developers.

### Settings

* Dark mode option.
* Language selection between English and French.

### Bonus

* Skippable welcome screen to greet the user.
* Tutorial that points new users towards important features.
* Help popup that explains important screens.

## Technologies Used

Signify is build upon the following crucial technologies.

* [Firebase](https://firebase.google.com/): User authentication and data storage.
* [MediaPipe](https://github.com/google-ai-edge/mediapipe): Detects hand positions.
* RandomForestClassifier: Recognizes ASL gestures using a pre-trained model.
* Model Loading: The RandomForestClassifier model is loaded locally for fast real-time classification.

## Key Decisions

Here's a list of solutions we've agreed on during the development of the project.

* Model Choice: Chose RandomForestClassifier for its high accuracy (99%) and mobile efficiency.
* Figma Design: We use [Figma](https://www.figma.com/design/2kzILCdZRQU1I76wimIaJg/Signify-App?node-id=0-1&p=f&t=qd1ptSS2CHtNNATg-0), to plan the app's UI efficiently.
* CI: The Continuous Integration (CI) system on Github runs tests, writes test reports, and builds an APK of the app, for a more streamlined development experience.
* Firebase Integration: Firebase is used for handling user authentication and data storage, for a centralised solution for saving user actions.
* Camera Access: Integrated CameraX API for smooth camera usage and real-time video processing.
* Meeting Schedule: We meet one evening per week to coordinate on the app's development.
* [Scrum Board](https://github.com/orgs/Signify-epfl/projects/2): The scrum board neatly organizes tasks for each sprint.
* Language Expansion: We've decided to focus on ASL with the potential to expand to British Sign Language (BSL) and French Sign Language (LSF) in the future.
