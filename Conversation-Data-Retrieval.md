# Examples of retrieving conversational data for our bot

## Ratings
file updated: every day 5 am

aws s3 cp s3://alexaprize/720500621654/Ratings/ratings.csv ~/Desktop/Logs/ratings.csv

## Feedback
file updated: every day at 5 am

aws s3 cp s3://alexaprize/720500621654/conversation_feedback.csv ~/Desktop/Logs/feedback.csv

## Frequent Utterances
updated file: every sat - 30 day rolling

aws s3 cp s3://alexaprize/720500621654/FrequentUtterances/FrequentUtterances_2019-10-17_2019-11-16.csv ~/Desktop/Logs/FrequentUtterances_2019-10-17_2019-11-16.csv

## Conversation Assessments
updated file: every sat

aws s3 cp s3://alexaprize/720500621654/ConversationAssessments/conversation_assessment_2019-11-16.csv ~/Desktop/Logs/conversation_assessment_2019-11-16.csv

## Topic Annotations
updated file: every sat

aws s3 cp s3://alexaprize/720500621654/TopicAnnotations/topic_annotation_2019-11-16.csv ~/Desktop/Logs/topic_annotation_2019-11-16.csv

## Get Actual Conversations
```
aws dynamodb scan \
     --table-name StateTable \
     --query "Items[*].[user_id.S,conversation_id.S,creation_date_time.S,a_b_test.S,chosenModule.S,response.S,request_type.S,text.S]" \
     --output text\
     > statetable.txt
```
NOTE: Gets all conversations in table since beginning of competition, not just new ones

## Python notebook to assess ratings of Emora vs Iris version

[Here](https://github.com/emora-chat/emora/blob/master/conv_summary.ipynb)

Prereqs: must have ratings.csv and statetable.txt already downloaded in the same directory as this file