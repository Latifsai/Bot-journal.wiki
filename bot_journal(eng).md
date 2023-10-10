Welcome to the Bot-journal!
## 1. Introduction
This document provides a description of the project to integrate OpenAI chatGPT and Whisper to create a Telegram bot capable of analyzing text and audio recordings, and then generating structured text based on the analysis.

## 2. Project Objective
The project's objective is to create a bot that allows users to send text messages and audio recordings on Telegram, and then receive structured text in response, devoid of unnecessary elements and ready for publication.

## 3. Technical Requirements

* OpenAI GPT-3 API - for processing text messages
* OpenAI Whisper API - for processing audio recordings
* telegram-bot library - for interacting with Telegram
* Java 17 - for bot development
## 4. System Architecture
* **Telegram bot**: This is the main interface for users through which they send messages to the bot.
* **OpenAI chatGPT**: This component is used to process text messages from users and generate structured text responses.
* **OpenAI Whisper**: This component is used to analyze audio recordings, extract textual information from them, and pass this information to OpenAI chatGPT for further processing.
_Continued_

## 5. Implementation Steps
1. Create a Telegram bot via BotFather and obtain a token for accessing the Telegram API.
2. Implement primary bot functions through basic commands.
3. Set up handlers for text and audio messages in the bot.
4. Interact with the OpenAI chatGPT API to process text messages and obtain structured responses.
5. Utilize the OpenAI Whisper API to analyze audio recordings and extract textual information.
6. Create logic for handling user requests and generating responses that adhere to project requirements.
7. Implement additional functions, such as text cleanup and formatting for publication.
8. Test the bot with various types of input data and usage scenarios.

## 6. Interaction Examples
### 1. Text Message Case:
* * User sends a message to the bot.
* * The bot forwards the received text to OpenAI chatGPT for processing.
* * The bot generates structured text, removing unnecessary elements.
* * The bot sends the structured text to the user.
2. Voice Message Case:
* * User sends an audio recording with speech to the bot.
* * The bot uses Whisper to analyze the audio recording and extract textual information.
* * The extracted text is passed to OpenAI chatGPT for processing.
* * The bot generates structured text, removing unnecessary elements.
* * The bot sends the structured text to the user.
## 7. Conclusion
This project involves the integration of OpenAI chatGPT and Whisper to create a Telegram bot capable of analyzing text and audio recordings and generating structured text. After the completion of this project, the bot will be ready for use and can be enhanced with various features to improve its utility and accuracy.