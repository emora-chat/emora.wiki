# 6/04/2020
* v2.40
* Changes:

    (4:48 AM)

    * Teleportation update
    * Sports update
    * News update, news invocation update
    * Fallback topic switch on topic request does not enter covered topics
    * Acknowledge if talked about topic before instead of returning in same conversation
    * Small hobby component added
    * Reading added
    * If exhaust all topics, use EVI
    * Returning user follow ups added
    * Topics don't repeat, if no new content, across conversations for returning users

    `Commit:` 3b21957d86ddf4ecdec05c6bbf6d68f76e25b617

    (3:49 PM)

     * added final coronavirus, removed out of date one
     * stop from returning to corona if already talked about
     * fixed reading
     * fixed teleportation transition grammar
     * added default exit out of school if not student and work already covered
     * promoted hobby after corona opening

    `Commit:` 19bbdcaa7bb63f46ab0aca2b632e5d0234acbffb

    (5:25 PM)

     * movies,sports,travel,activity added as repeatable topics for returning users

    `Commit:` dff88205403196b3c8e57ef58a1076531d3b9b01

    (2:24 AM)

     * more global nlu added
     * user profiling based transitions attached to non-life components
     * bug fixes

    `Commit: cb1a7697d4345cac3535009aa5db7e9faff75feb` - Final

# 6/02/2020
* v2.40
* Changes:

    (2:15 AM)

    * Added updated Travel (A/B test)
    * Added common sense reasoning (CSR) to life components
    * Added profiling-based transitions between life components based on CSR

    `Commit: 5d2675c1dda86c8515b948248d38a495b38ee54e`

    (12:20 PM)

    * Fixes to vacations and relationship states

# 6/01/2020
* v2.40
* Changes:
    * Returning user confirmation added to opening (10:39 AM)
    * Updates to life components (animals) and global nlu (favorite x) (10:39 AM)

    `Commit: f92a9f8d61f89c78f88822f515babb4859db8b9e`

    * Fixed natex in returning user confirmation (12:23 PM)
    * Added "repeat" handling for stdm components (12:23 PM)

    `Commit: b57d8ddd602fc214bb5f5eddc030fb85d0f9c875`

# 5/31/2020
* v2.40
* Changes:
    * AB Test with updated Pets (animals) (4:30 PM)
    * Updates to life components (4:30 PM)
    * Promoted student to follow rapport-building topic (6:00 PM)

`Commit: `

# 5/28/2020 (9:45 AM)
* v2.40
* Changes:
    * Variety of bug fixes in states of activity,sibling
    * Variety of bug fixes in common nlu (Agree,Disagree)
    * Added goal stack handling of external components
    * Pet/Travel update
    * Music/Movies update
    * Global NLU updates

`Commit: 23c49ab55741e97d8e4b6aaee7883b81890d641c`

# 5/27/2020 (5:00 PM)
* v2.40
* Changes:
    * Life update - added corona opening and kids
    * Component rearrangement for better transitions
    * ignore "<animal> racing" in global nlu
    * Sports update

`Commit: 5416731f6e586e55f9ee8043fa6b40c733107d81`

# 5/27/2020 (1:52 AM)
* v2.39
* Changes:
    * video games available all conversations by request
    * Life update

`Commit: 0095271e02501866c7c9bf8d3acf7c2036c0802e`

# 5/25/2020 (11:12 AM)
* v2.38
* Changes:
    * video games only after activity, on request, and as low priority random suggestion
    * updated life:student and life:worklife added
    * AB Test: opening with life vs opening with activity
    * Travel Update
    * Sports Update

`Commit: b11f50eae0c0f17c21e0942fcb22f3bac6422214`

# 5/22/2020 (11:07 PM)
* v2.37
* Changes:
    * Student projects added
        * Video Games (AB test with not being in)
    * News promoted
    * virtual world bug fix
    * shortened VR transitions between comps and from activity

`Commit: 80d86e0e06a0ea3f04b58e6bb8844a918b57a06d`

# 5/22/2020 (2:41 PM)
* v2.37
* Changes:
    * Removed life components that under development
    * Updated house, worklife, school life components
    * AB test established for life vs no life

`Commit: 53741bf0499cb75c1cd5d81b8d3361dcca6a2d28`

# 5/21/2020 (10:20 PM)
* v2.36
* Changes:
    * Fixed bugs in vr & global nlu

`Commit: 10d2c01a9512e6d16912d7e3d1bfbaf031d31608`


# 5/21/2020 (3:10 PM)
* v2.35
* Changes:
    * Travel update
    * Pet update
    * Sports update
    * News update

`Commit: ae167b65a3f8b26c2eb4efef6131c00120c351d0`

`Commit: 1d4eef30e8a9b09d11ae8be2943819f3c27805a9` (4:36 PM) - VR_experience added as ab test with original vr

# 5/20/2020 (6:35 PM)
* v2.34
* Changes:
    * Fixed topic switch in opening bug

`Commit: 00f73aa18b651428d5fc03c5af286991db59dbbc`

`Commit: 7662539d78d16fb4d982d91f83933e926c8302db (10:40 PM)` - handles user testing for memory of name, fixes missing state error in global nlu

# 5/20/2020 (12:20 PM)
* v2.33
* Changes:
    * Refactored dialogue manager for improved encapsulation and topic transitioning
    * Travel update
    * Removed outdated breaking news
    * Linked appropriate activity responses to coronavirus component
    * Removed global statistics from new user greeting
    * Fixed topic similarity Macro bug

`Commit: 63d6d4c4d414fda090601192f3c5e2d251f21032`

# 5/19/2020 (11:25 AM)
* v2.32
* Changes:
    * pets update
    * travel update
    * news update
    * topic switch by similarity added (default version only)

`Commit: 3ca51390050592cc8793912c2d6c4344cd2d5dfc`

# 5/18/2020 (12:15 PM)
* v2.31
* Changes:
    * sports update
    * added global nlu to all components

`Commit: 88cc29f36e6eec1e093520a8b0af971fea306f8d`

# 5/17/2020 (1:15 AM)
* v2.30
* Changes:
    * pets update
    * removed jasons coronavirus due to bugs

`Commit: e27717754f55b0b33550317e91daa65eee29fbba`

# 5/12/2020 (1:34 AM)
* v2.29
* Changes:
    * name+activity opening only
    * life components added after activity and as random suggestion
    * news added as something people can request

`Commit: 0f3c86f3afec979e46989591f09cd8f27665ecca`

# 5/11/2020 (10:55 AM)
* v2.28
* Changes:
    * old corona opening back in
    * Update sports

`Commit: 684a476b6eec9fa8afc5b21b565e1a26ed1ee167 `

# 5/7/2020 (4:01 PM)
* v2.27
* Changes:
    * new opening only, old coronaviruses if people ask for more coronavirus info
    * Update jason coronavirus
    * Update travel
    * Update sports

`Commit: af32f3dd2f8703cb50e88dab397a7caa30fd8937`

# 5/2/2020 (1:34 AM)
* v2.26
* Changes:
    * added new opening (A/B test with current version) back

`Commit: b01461fb6c358361742d4114f65bee172e9e4a93`

# 4/29/2020 (6:17 AM)
* v2.25
* Changes:
    * removed new opening - didn't seem to make an improvement over current opening

`Commit: c9f7c16be9efb5e98ff6758db9d39715fe353044`

# 4/27/2020 (3:56 AM)
* v2.24
* Changes:
    * added new opening (A/B test with current version) - introductory opening, early exit handling, shorter corona
    * updated VR language

`Commit: 27265ffbbcf8303f636f49e87cb08db6fb61f64e`

# 4/23/2020 (3:33 PM)
* v2.23
* Changes:
    * updated pets, travel, music, sports
    * updated coronavirus stats Jason
    * removed stop intent classification due to false positives with high probability (no way to ignore), relying on stop handler only now

`Commit: 28e8ee10e0e241c3000f85f74dd9dfc50e818105`

# 4/17/2020 (7:42 PM)
* v2.22
* Changes:
    * demoted outdoors from common error transition out of activity
    * first topic is James coronavirus; Jason's if requested (based on 0.1-0.2 average score difference through a/b test results)
    * updated pets, travel


`Commit: a5b887fdc456cf049293046f48d20f30fb985e80`

`Commit: 284c4c3e53966e3572382fb3fb9a5fbd5b9e9fba` (8:44 PM - updated movies,sports)

# 4/17/2020 (1:31 PM)
* v2.21b
* Changes:
    * movies/music update
    * breaking news, random after long components (VR,music,movies) or if no preplanned transitions found

`Commit: 3dc94410ac0354cbacddc1ffcd32290ffa12bae4`

# 4/16/2020 (4:18 PM)
* v2.21
* Changes:
    * pets update (Xiang updates plus Sarah language fixes)
    * coronavirus (james) rare repetition case fixed
    * small frustration update with more coverage

`Commit: 1c80287d79ff6fdc3b0034ba52defba3dfdf7716`

# 4/14/2020 (7:47 PM)
* v2.20
* Changes:
    * movies update
    * music update
    * pets update
    * travel update
    * coronavirus (jason) ends with activity
    * activity goes to life components 100%, if appropriate
    * life components as regular priority suggestion

`Commit: 09a1a72ee48b5f972993d2caeac2e4f1c617c57f`
`3a1a4bef11cd5b1b65c63aacc43b70e546e5e7a6` (4/15 8:19PM 2.20b - DM upgraded to 9 worker threads from 5, Amazon conducting load testing tonight)

# 4/13/2020 (2:50 AM)
* v2.19
* Changes:
    * removed Easter opening
    * movies update
    * coronavirus Op ends only with activity
    * activity goes to life components 50%, if appropriate
    * life components as low-priority random suggestion

`Commit: d7b2029fc2673a3d49c65ac23bd144041c69f7c0`

# 4/11/2020 (5:51 PM)
* v2.18
* Changes:
    * added Easter opening
    * updated topic switch request phrases

`Commit: d2e69fc7b7159c63c713d21cccb421ab03127a35`

# 4/10/2020 (8:57 PM)
* v2.17
* Changes:
    * Updated Pet
    * Updated Travel
    * Bug Fix to Entity Linker
    * Small language addition to opening if haven't met person before
    * If user says "idk" to first AR utterance, exit AR convo

`Commit: aa7a1b5aeb794d852a7de665b01effac7e84938c`

`2163d2a983c7f0e346e6504ef34debf54415c95d` (10:29 PM 4/10 - sports update)

`6c2ce6f164a600aaf4afa01d69835216ede88291` (1:43 AM 4/11 v2.17b - critical entity linker bug patch (monitor for success) )

# 4/08/2020 (11:03 PM)
* v2.16
* Changes:
    * Added updated Travel
    * Added early exit to VR if user not interested in AR, shortened AR last question sequence

`Commit: 04608a587c5d51bdf0f5fd39dfe416b4f9d1c3af`

`3163ab64a33aabc29aa2811faf0d1cb550213b1e` (1:05 PM 4/09 2.16b - sports update - soccer and baseball added)

`d60668ed4446f1417e613af5025546b969f82827` (2:03 PM 4/09 2.16b - movies update)

`67981e38b10197c233165c66055246ce6e49d2d8` (11:39 PM 4/09 2.16b - entity linker bug fix)

# 4/08/2020 (3:35 PM)
* v2.15
* Changes:
    * Removed activity as first topic, but made it option after coronavirus opinion (James)

`Commit: 38d0feecb712a1643da7e6f13873203600641214`

# 4/07/2020 (6:47 PM)
* v2.14
* Changes:
    * Movies Update/Bug fixes
    * Music Update/Bug fixes
    * Added Jason's coronavirus as third first topic option
    * Entity Linker bug fix

`Commit: 869e073e4807882001ca2bb37ec961c6a8df8afa`

# 4/06/2020 (4:59 AM)
* v2.13e
* Changes:
    * Added error handling to DM for gate/memory loading for component names that have been removed

`Commit: 86d9da5b1f7b6bc75e7963112cbc752b5e7f5edb`

# 4/05/2020 (4:03 PM)
* v2.13d
* Changes:
    * Updated stop handler (i wanna end this conversation, i dont wanna talk with you, etc)
    * Removed travel from being suggested until updates are available

`Commit: e3ee6746253c682f772907aa6c08fc2b729cca46`

# 4/02/2020 (10:23 PM)
* v2.13
* Changes:
    * Added transitions between activity first topic to others

`Commit: 69bbcd56f9320e300c6e6b916dc3c591ca7fe72c`

`Commit: 2268a932fbbbe7966d12dc2e4ffb218a92be9946` (12:29 AM 4/03) v2.13b - added handler of uncovered topic switch requests

`Commit: d5aa6a1768a99e6d33fe8ebb5b2fcea2acb31c00` (9:36 AM 4/04) v2.13c - removed birthday component, removed one-word "sleep" from stop handler

# 4/02/2020 (2:25 AM)
* v2.12
* Changes:
    * Removed April Fools Day

`Commit: 14a5fabe5d2bf852400a725fffd1467d326ea0fb`

# 4/01/2020 (4:35 AM)
* v2.11
* Changes:
    * Added small April Fools Day acknowledgement to opening
    * Updated coronavirus total in coronavirus_op

`Commit: 5046f6c25cf7c540877d63edb2e4200f917de6ca`

# 3/29/2020 (11:22 PM)
* v2.10
* Changes:
    * Removed Jason's coronavirus until facts are updated
    * Added general activity as opening topic
    * Update to Movies
    * Update to Music
    * Update to Sports
    * Fixed priority of transitions to demote some less-mature components

`Commit: 196a65c467f7d1383f6a64423673f80fb0b32017`

`9fff4aedae35ff43c70f1f26443f0a05207311511` - (3/30 3:05 AM) added updated coronavirus_op as alternate opening topic

# 3/26/2020 (11:01 PM)
* v2.9
* Changes:
    * If person says no to talking about coronavirus, skip all coronavirus-related transitions and pick first topic
    * Removed CancelIntent as exit condition, "alexa cancel" handled in stop_handler state machine
    * Fixed bug in travel_topic_switch and coronavirus_op_topic_switch
    * Added early exit condition on augmented reality if person does not know anything about it
    * Moved Eviresponsegetter and amazonintent into same NLP parallel slot to reduce latency

`Commit: 7e107f3503f328a4679c5ac5e0d006c96d0653f1`
`Commit: acc540fe9a54c9a719a0422bb6ecefe6477da0c5` - fixed movie bug (3/27 - 12:40 AM)

# 3/24/2020 (2:40 PM)
* v2.8
* Changes:
    * Updated stats used in Jason's Coronavirus
    * Jason's Coronavirus after opening, James' Coronavirus if topic requested
    * Bug fixes for Travel and Pets, added open domain questions for both components
    * Update to Movies/Music: backlogging unpicked questions if the score was overwritten; readability and style enhancements
    * Removed Selfdriving component as suggested topic, available if topic requested
    * Added transitions between travel and other topics, low priority to monitor significant travel Macro bug fix

`Commit: 2570812ac22692783cd3f58c4233ab03b9c520f3`

# 3/19/2020 (11:26 PM)
* v2.7
* Changes:
    * Update to Sports regarding Coronavirus and to fix timeout by removing prints (monitor to see if helped)
    * Update to information used in Jason's Coronavirus
    * Update to Travel (cities list)

`Commit: 24c3482c248b17508b43782fe016120b0346492d`

`Commit: 905ce43a88d207ddd7a9fc3475e37f192b90942b` - increased DM timeout (3/20 2:51 AM)

# 3/19/2020 (12:38 AM)
* v2.6
* Changes:
    * Ran Cobot Update - caused Live module to reboot with no warning!!
    * Pushed faster but untested version of system to quickly stabilize Live module rebooting (Dialogue Manager model loading)
    * Added EVI as NLP preprocessing only
    
    * After initial push:
        * Fixed DM globals bug (causing bad responses on topic switch requests and when topics exhausted)

`Commit: 7bdcf50bae38c543a355389f4a87077499b655cb`

# 3/17/2020 (6:44 PM)
* v2.5
* Changes:
    * Added Coronavirus Opinion based opening (randomly selects info-based or opinion-based)
    * Added inter-topic transitions (to replace random jumping)
    * Added Autonomous Vehicles
    * Added Travel
    * Updated Pets

`Commit: 03f9ae8be32c6338e42af491f4f681101f7950df`

# 3/12/2020 (3:23 PM)
* v2.4
* Changes:
    * Added Coronavirus right after Opening
    * Added transitions between Coronavirus -> Pets, VR, Sports
    * Updated Opening Natexes when giving statistics

`Commit: 3c7e4eef1a2528294b7aa0ea2952262f2e69d02d`

# 2/26/2020 (4:27 PM)
* v2.3b
* Changes:
    * Added VR and birthday as opening topics

`Commit: d8ea298b2655cda49e96553c4b8af1f0d4c84b42`

# 2/25/2020 (7:04 PM)
* v2.3
* Changes:
    * Added VR
    * Added birthday
    * more topic-switch request NLU handled

`Commit:`

# 2/23/2020 (2:47 AM)
* v2.1b
* Changes:
    * Bug fixes to hobby repeating itself
    * Topic transition updated to handle frustration of user
    * Modified Movies response to unrecognized response to "what is the last movie you liked"

`Commit: ff038cab5edfabdf9595882d9bdb9cb510f4cf92`

# 2/21/2020 ()
* v2.1
* Changes:
    * Bug fixes to Sports and increased conversational depth for Sports


# 2/20/2020 ()
* v2.0
* Changes:
    * Unified dialogue management architecture that initiates topic transitions (instead of just reacts)
    * Added Family (lowest priority topic)

```
Commit: 
05c5b1c1cce5afff8343795768b72c490e59ea88 (fixed missing Amazon profanity classifier)
e2f2a9e546ef960cc9702d1791e4e753b0058946 (fixed missing "Hi Alexa Prize Socialbot" opening if topic initiated during Launch Request)
eb866d3fef95f91daf239e8c67032a272326e811 (orig)
```

# 2/14/2020 (10:21 PM)
* v1.13
* Changes:
    * Updates to Opening (added teleportation talk after opening, before moving on to general topic prompt)
    * Added Pets

`Commit: 4c9c8c4163eaa182f0914470883a2e3a4db6f6a6 (most updated version, small bug fixes)`


# 2/13/2020 (5:40 PM)
* v1.12
* Changes:
    * Updates to Opening (added Valentines Day opening)
    * Updates to Hobby (better error handling of opening turn)

`Commit: 0e1c06dbc84912abcc95a7e6b15773db3cf18a7c`

# 2/12/2020 (1:43 PM)
* v1.11 (whoops, could've used 1.10 but I thought that was the previous version) 
* Changes:
    * Updates and Bug fixes to sports 
    * Updates to Music/Movies
    * Added Hobby (initial reading conversation)
    * Added Family (valentines day plans)

`Commit: 48141ccb63d8f1be55a62379bf59bb97e5fb044b`

# 2/7/2020 (9:58 PM)
* v1.9
* Changes:
    * Bug fixes to sports (may still be one critical bug about user attributes, monitoring)
    * Removed Hobby, Family, Fallback transitions (based on recent rating distribution in tandem with user attribute bug above)

`Commit: a1c1cd80b143c2a15ed4794b87238a78c59d0eaf`

# 2/5-6/2020
* v1.8b,c
* Changes:
    * Bug fixes to opening and topic suggestion
    * Update to Sports
    * Update to Exhandler

# 2/3/2020
* v1.8
* Changes:
    * Hobby updated (content)
    * Opening updated (diversity)
    * Exhandler updated
    * Sports updated (content)
    * Family added


`Commit: b0942e111c5ae2ac935a98af162ff5b8a474dea8`

# 2/2/2020
* v1.7
* 100% to Emora
* Changes:
    * Initial Hobby component added
    * Cobot bug fix (for State Manager persist_state())

`Commit: a3549cca599932b7de024b938c49357e1a9f22f0` 

# 2/1/2020
* v1.6
* 100% to Emora
* Changes:
    * Fixed NLU bug in opening that didn't handle negation correctly
    * Better error handling added to Customized Intent 

# 1/31/2020
* v1.5
* 100% to Emora
* Changes:
    * Jason's Exception handler added (covers Food items mainly) (exhandler)
    * State machine added for handling currently unhandled cases of user trying to stop the conversation (stophandler)
    * Ran cobot update to increase memory reservation of modules and deploy exception handler module

`Note: 76b3a04a81554a82e1a6777dd4a46855a6e7eb2e`

# 1/30/2020
* v1.4
* 100% to Emora
* Changes:
    * Improved customized intent
    * Opening transformed to new STDM format
    * Bug fixes to Music and Movies

`Note: de27e73018dd50d0ab89c0abe6e2c01491037222`

# 1/29/2020
* v1.3
* 100% to Emora
* Changes:
    * Patched DynamoDB latency
    * Added consideration of topic classifier `stop` label when ending the current conversation
    * Sports update (e.g. kobe bryant event, etc.)

`Note: 0f40fe5121be1580b13258bb13f31195563e4e34`


# 1/28/2020
* v1.2
* 100% to Emora
* Changes:
    * Sports (new dialogues, and fixed bug with favnbaplayer)
    * RankingStrategy uses topic classifier to upweight identified topic module
    * Added DynamoDB latency logging

`Note: <todo - get>`

# 1/24/2020
* v1.1
* 100% to Emora
* Changes:
    * Movies (fixed bug with keywords conditional)
    * SessionEndedRequest routes immediately to providing response, instead of running through entire system

`Note: e4ff20ee7ca326b9ca5344c7c9cb7abbcf194962`

# 1/23/2020
* v1.0
* Reactivation after failure causing downtime
* 100% to Emora
* Changes:
    * Sentiment model (in amazonnlp remote module) changed from AllenNlp to NLTK Vader
    * Added Music
    * Removed Pets
    * Updated suggested topics at termination of other topics (sports, opening)

`Note: 5bd8f1b4a9978be8422a3545bc76510b6d025d5e `

# 1/19/2020
* 50/50 split between Emora and Iris
* Emora has:
    * Movies
    * Sports
    * Pets
    * Opening (state machine version)
    * Fallback Transitions
    * Evi
* The following in-development components are not Live:
    * Music (slows down the entire system)
    * News (gets stuck in loop on "would you like to hear trending news" when you say yes, disruptive)

`Note: f042220f3a31f5fd677d2ffecaa7b75d7977b767`

# 12/25/2019
* 100 ratio to Iris

`Note: 6b61d10b1f119d4a9f3672f69425753a78932500`

# 12/24/2019
* 70/30 split between Iris and Emora
* Emora has 12/18's updates and
    * updated Opening with bug fixes

`Note: 1bc41b2fbeba60bc610edf96f8ad904e30260dc1`

# 12/18/2019

All traffic sent to Iris still 
* Setup for better Emora testing by pushing through to Live the consolidation of nounner and evibot, and fall back transitions, implication rules, and holiday FSM (don't affect Iris)
* Beta version has 
    * updated Movies/Music for holiday
    * Pets module added
    * Holiday FSM added

`Note: LIVE: 1d200bea24ddaef34b3abf5d523db08074f8244f // BETA: a391b4026b910a2e594698c5393a1101ac5e0104`

# 12/12/2019

All traffic sent to Iris, to accommodate Opening bugs that seem to be decreasing Emora score

`Note: 155f9b72b2f10907d1c65b87512b7e1e8f35f8b4`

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

| dates | version | avg rating | 80% CI | count |
| ------- | ------- | ------- | -------    | ------- |
| 04-03 to 04-03 | Emora2.13  | 3.71 | 3.45,3.97 |   47 |
| 04-03 to 04-04 | Emora2.13b | 3.59 | 3.51,3.67 |  495 |
| 04-04 to 04-05 | Emora2.13c | 3.45 | 3.37,3.53 |  551 |
| 04-05 to 04-06 | Emora2.13d | 3.45 | 3.32,3.58 |  241 |
| 04-06 to 04-07 | Emora2.13e | 3.54 | 3.47,3.62 |  597 |
| 04-07 to 04-08 | Emora2.14  | 3.45 | 3.34,3.55 |  291 |
| 04-08 to 04-09 | Emora2.15  | 3.63 | 3.50,3.77 |  191 |
| 04-09 to 04-09 | Emora2.16  | 3.63 | 3.49,3.77 |  159 |
| 04-09 to 04-11 | Emora2.16b | 3.65 | 3.57,3.73 |  573 |
| 04-11 to 04-11 | Emora2.17  | 3.50 | 3.33,3.67 |  114 |
| 04-11 to 04-11 | Emora2.17b | 3.50 | 3.37,3.62 |  221 |
| 04-11 to 04-13 | Emora2.18  | 3.58 | 3.50,3.66 |  544 |
| 04-13 to 04-14 | Emora2.19  | 3.74 | 3.67,3.81 |  655 |
| 04-14 to 04-16 | Emora2.20  | 3.64 | 3.56,3.72 |  484 |
| 04-16 to 04-16 | Emora2.20b | 3.55 | 3.45,3.65 |  321 |
| 04-16 to 04-17 | Emora2.21  | 3.51 | 3.41,3.62 |  305 |
| 04-17 to 04-17 | Emora2.21b | 3.58 | 3.44,3.72 |  178 |
| 04-17 to 04-23 | Emora2.22  | 3.61 | 3.58,3.65 | 2461 |
| 04-23 to 04-27 | Emora2.23  | 3.60 | 3.55,3.64 | 1456 |




