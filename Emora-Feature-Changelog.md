
# 12/08/2019
50/50 split between Emora and Iris deployed
* All from 12/07/2019
* Updated fallback transitions:
    * asks general opinion question on what user said for one turn only
    * then defects to AIML to be selected when no other component understands

`Note: Commit 4a0421ecf9580521de40f7ae0d22c4e22867a945`

# 12/07/2019
50/50 split between Emora and Iris deployed

Modules include: 
* All from 12/04/2019
* No Emora Preferences
* New Fallback transitions:
    * asks general opinion question on what user said
    * supercedes AIML to be selected when no other component understands
    * after 2 consecutive fallback turns, tries to redirect to another component (only movies at this point)

# 12/04/2019
60/40 split between Emora and Iris deployed

Modules include: 
* All from 11/20/2019
* Music

# 11/20/2019
## NLP Pipeline

* Amazon Intent and Topic

    * Uses the provided Amazon API to retrieve intent and topic classification for an utterance based on its content and the dialogue history.

* Nounner (Nounphrase detection and NER)

    * Uses spacy to identify noun phrases in an utterance and any named entities.

* Coreference

* Customized Intent

## Response Generators
* EviBot

    * Uses the provided Amazon API for EviBot that can retrieve answers to supported questions and truncates the retrieved answer to two sentences.

* Opening

Updated opening to handle various cases.

* AIML


* Movies

    * Engages user in a semi-templatized conversation for several turns. Able to fetch information about recent movies, as well as old, and recommend them based on several features, including genre, actors, director or keywords.

* Emora Preferences
    * Give basic conversations about Emora's preference on topics like movies, music, etc; Direct conversations to other components on topics that Emora is capable of; Collect and give information as reference to other components using statistics collected from previous conversations.




