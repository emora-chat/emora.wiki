# Examples of retrieving conversational data for our bot

## Beta Tester Feedback

aws s3 cp s3://alexaprize/720500621654/Ratings/beta_user_ratings.csv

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
