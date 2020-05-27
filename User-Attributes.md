This page describes all of the variables that are saved to the user attribute table. 

For components within framework:
* To save a variable to the user attribute table, just capture the variable using
$var=value Natex notation.

For components out of framework:
* To save a variable to the user attribute table, update the "user_attributes" field of your return response from handle_message like

```
return 
{
   "response": "<response>",
   "user_attributes":
      {
         "gender": "female"
      },
   "context_manager":
      {
         ...
      },
   "score": <float value between 0 and 1>
}
```

Document all variables you capture as user attributes with their exact names and data types below. If your component is within framework and you have variables you want to exist cross-conversation (not just cross-turn within a single conversation), indicate that on this page as well and ping Sarah on teams so she can update the storage/retrieval of these variables to Cobot.

## Opening

| name | type | values | cross-conversation|
| --- | --- | --- | --- |
| username | string | "sarah","tom", etc | yes
| gender | string | "male", "female" | yes
| user_type | string | "new", "freq", "infreq" | yes

## Activity

| name | type | values | cross-conversation|
| --- | --- | --- | --- |
| likes_outdoors | string | "True", "False" | no
| chore | string | "clean", "vacuum", etc. | no
| errand_dest | string | "store", "bank", etc. | no
| homework | string | "paper", "assignment", etc. | no
| dest | string | "museum", "park", etc. | no
| errand_dest | string | "store", "bank", etc. | no
| console | string | "playstation", "xbox", etc. | no
| exercise | string | "run", "yoga", etc. | no
| watching | string | "television", "netflix", etc. | no
| contact | string | "mom", "sister", etc. | no
| animal | string | "dog", "cat", etc. | no
| hobby | string | "reading", "paint", etc. | no
| shopping_challenge | string | "True", "False" | no

## Life

| name | type | values | cross-conversation|
| --- | --- | --- | --- |
| user_likes_home | string | "True" "False" | no
| has_job | string | "True" "False" | no
| user_likes_hosting | string | "True "False | no
| home_type | string | house, dorm, apartment, ... | no
| lives_with | set | {}, {"dad", "brother"} | no

## Virtual Reality

| name | type | values | cross-conversation|
| --- | --- | --- | --- |
| useVR | string | "True","False" | yes

## Pets
| name | type | Example |
| --- | --- | --- |
| name | string | ("Max" .... ) |
| type | string | ("dog", "cat", "bird" ...) |
| breed | string | ("husky", ...) |
| movie | string | ("Bolt" .... ) |

## Sports
All sports attributes are in "user_attributes" - "favorites" - ..
| name | type | Example |
| --- | --- | --- |
| favsport | list of strings | ("basketball","soccer", ...) |
| nbagames | list of strings | ("202000101GSW" .... ) |
| favplayer | string | ("Stephen Curry", "Lebron James", "Michael Jordan", ...)  |
| location | list of strings | ("Atlanta", "Los Angeles" ...)  |
| favteam | string | ("Golden State Warriors", ...) |

## COVID19
| name | type | Example |
| --- | --- | --- |
| stayhome | boolean | (True, False) |
| location | string | (georgia, dekalb) |


## Travel

## Teleportation
* none yet

and so on