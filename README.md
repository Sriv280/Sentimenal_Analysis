# Speech-Based Sentiment Analysis Using Whisper and gTTS

## Overview

This project analyzes the sentiment of a speech recording. 
The user uploads a speech audio file, which is converted into text using Whisper.
The extracted text is then analyzed to determine whether the sentiment is Positive or Negative.
Finally, the result is converted back into speech using gTTS.

Objective

   To develop a system that can:
*Convert speech into text
*Analyze the sentiment of the text
*Convert the sentiment result into speech


## Tools Used
- Python
- Whisper
- Transformers
- gTTS
- Google Colab

## Workflow
Working
Step 1: Upload Speech File:
     The user uploads an audio file such as MP3 or WAV.

Step 2: Speech-to-Text:
  The uploaded audio file is converted into text using Whisper.
Example:
Speech:
"I am happy with the service."
  
Text:
"I am happy with the service."

Step 3: Sentiment Analysis:
  The extracted text is analyzed using a sentiment analysis model.
  The model identifies whether the sentiment is Positive or Negative.
Example:
Output: 
  POSITIVE
  NEGATIVE

Step 4: Text-to-Speech:
  The sentiment result is converted into speech using gTTS.
Example:
"The sentiment of the given speech is POSITIVE."

Conclusion :-
This project combines Speech-to-Text, Sentiment Analysis, and Text-to-Speech technologies into a simple application.
It takes speech as input, identifies the sentiment, and announces the result through voice output.
