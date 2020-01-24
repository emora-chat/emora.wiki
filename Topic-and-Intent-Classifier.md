# **Intent Classifier:**

We have a Mixture of expert’s model

## 1 – Cobot Intent classifier: 
A contextual Intent classifier that classifies User intents based on the current and preceding utterances.

### 	Intents From Amazon:
	ClarificationIntent, General_ChatIntent, Information_DeliveryIntent, Information_RequestIntent, InteractiveIntent, Multiple_GoalsIntent, Opinion_ExpressionIntent, Opinion_RequestIntent, OtherIntent, Topic_SwitchIntent, User_InstructionIntent

Other: other contains other labels that we do not support and are not accurate and important

## 2- Customized intent classifier: 
A deep learning model that classifies utterances into 3 classes. This is an utterance-based classifier.


### 	Intents from Customized Classifier:
	This is a deep learning model train on Three additional intents such as Acceptance and Reject and another intent Other.


# Topic Classifier:

We also have a Mixture of expert’s model

## 1 – Cobot Topic classifier: 
A contextual Topic classifier that classifies topics based on the current and preceding utterances.

### 	Topics from Amazon:
	Entertainment_Books, Entertainment_General, Entertainment_Movies, Entertainment_Music, Inappropriate_Content, Interactive, Other, Phatic, Politics, Science_and_Technology, Sports.


## 2- Customized Topic classifier: 
A deep learning model that classifies utterances into 18 classes. This is an utterance based classifier.

### 	Topics from customized topic classifier:
	music, news, movie, opinion, howto, celebrities, attraction, sports, literature, fashion, chitchat, food, weather, fitness, games, greeting, pets_animals, cars.

# When do we need to Follow_Up:

## 1-	Current Topic is the same as the previous topic

User: Let’s talk about Michael Jackson      Topic: Music, Intent: information_request<br />
Bot: sure, I like “Dangerous” song, wanna know about it           ----<br />
User: how about Bruno Mars hits   Topic: Music, Intent: information_request<br />

## 2-	User Accept our Request:

User: Let’s talk about Michael Jackson      Topic: Music, Intent: information_request <br />
Bot: sure, I like “Dangerous” song, wanna know about it        ---- <br />
User: yes, sure   Topic: Other or Music, Intent: Acceptance <br />


# CAVEAT: 

We have a contextual topic and intent classifiers, so the topic and intent of the same utterance might be different in different situations based on the previous utterances.


To access the Topics and Intents and their associate confidence

final_topic = msg[customizedintent][topic]

final_topic_confidence = msg[customizedintent][topic_prob]

final_intent = msg[customizedintent][intent]

final_intent_prob = msg[customizedintent][intent_prob]


