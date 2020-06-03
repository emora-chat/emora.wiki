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

## Work
| name | type | Example | Cross Conversation
| --- | --- | --- | --- |
| is_employed | string | "True", "False" | Y |
| is_retired | string | "True", "False" | Y |
| job | string | nurse, teacher, ... | Y |
| likes_job | string | "True", "False" | Y |
| loves_job | string | "True", "False" | Y |
| job_dept | string | medicine, fast food, human resources, ... | Y |
| job_loc | string | mcdonalds, target, store, ... | Y |
| younger_job_wish | string | same as `job` | Y |

## Sibling
| name | type | Example | Cross Conversation
| --- | --- | --- | --- |
| sibling | string | sister, brothers, zero, ... | Y |
| gets_along_with_sibling | string | True, False | Y |
| older_child | string | True, False | Y |
| wants_siblings | string | True, False | Y |

## School
| name | type | Example | Cross Conversation
| --- | --- | --- | --- |
| is_student | string | True, False | Y |
| is_child | string | True, False | Y |
| likes_school | string | True, False | Y |
| favorite_subject | string | True, False | Y |
| club | string | True, False | Y |
| thinks_of_clubs | string | dumb, stupid, ... | Y |
| in_elementary_school | string | True, False | Y |
| in_middle_school | string | True, False | Y |
| in_high_school | string | True, False | Y |
| in_college | string | True, False | Y |
| graduated | string | True, False | Y |

## Relationships
| name | type | Example | Cross Conversation
| --- | --- | --- | --- |
| partner | string | boyfriend, husband, ... | Y |
| relationship_status | string | single, married, divorced, ... | Y |
| partner_name | string | bob, jill, ... | Y |
| entered_marriage | string | True, False | Y |

## House
| name | type | Example | Cross Conversation
| --- | --- | --- | --- |
| is_adult | string | True, False | Y |
| introduced_virtual | string | True, False | Y |
| user_likes_home | string | True, False | Y |
| far_family | string | sister, mother, ... | Y |
| user_likes_hosting | string | True, False | Y |
| lives_alone | string | True, False | Y |
| home_type | string | apartment, dorm, house, ... | Y |
| lives_with | string | sister, mother, ... | Y |

## Baby
| name | type | Example | Cross Conversation
| --- | --- | --- | --- |
| entered_kids | string | True, False | Y |
| has_children | string | True, False | Y |
| child_age | string | one, eighteen, ... | Y |
| wants_kids | string | True, False | Y |
| children | string | son, daughter, ... | Y |
| expecting_children | string | True, False | Y |
| baby | string | baby, ... | Y |
| toddler | string | toddler, ... | Y |
| teen | string | teenager, ... | Y |
| teenage_children | string | True, False | Y |
| adult_children | string | True, False | Y |

## Coronavirus
| name | type | Example | Cross Conversation
| --- | --- | --- | --- |
| okay_in_corona | string | True, False | Y |

## Vacations (renaming of Travel)
| name | type | Example | Cross Conversation
| --- | --- | --- | --- |
| talked_about_city | string | new york, orlando, ... | Y |
| food | string | macaron, french dip sandwich, ... | Y |
| attraction | string | space needle, eiffel tower, ... | Y |
| movie | string | sleepless in seattle, 50 first dates, ... | Y |
| user_fav_city | string | michigan, tallahasee, ... | Y |

## Animals (renaming of Pets)
| name | type | Example |
| --- | --- | --- |
| pet_name | string | "Max" ....  |
| pet_type | string | "dog", "cat", "bird" ... |
| pet_subj | string | he, she, your cat, ... |
| pet_obj | string | him, her, your dog, ... |
| hiding_type | string | behind, under, ... |
| hiding_place | string | bed, couch, ... |
| taught_trick | string | shake hands, stay, ... |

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

## Virtual Reality

| name | type | values | cross-conversation|
| --- | --- | --- | --- |
| useVR | string | "True","False" | yes

## Teleportation

None