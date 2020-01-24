# Overview

There are two DynamoDB tables for housing user attribute information.
* UserTable(Beta): Stores the attributes identified for each individual user, persistent across turns and conversations
* GlobalUserTable(Beta): Stores the summary statistics of attributes for users, stratified by name and gender. These statistics are updated in real-time during the conversations.
 
### Example User Table Record(s)
```
    {
        user_id:
        username: "james"
        gender: "male"
        favorite: { "book": ["harry_potter"] }
        hobby: ["video_games", "reading"]
    },
    {
        user_id:
        username: "sally"
        gender: "female"
        favorite: { "food": ["cookies"], "movie": ["alice_in_wonderland"] }
        hobby: ["cooking"]
    },
    ...
```
### Example Global User Table Record(s) 
```
    {
        'stratifier': 'username',
        'stratifier_value': 'james',
        'data': {
            'countnum': 4,
            'hobby': {'basketball': 3, 'cooking': 1},    # count of each hobby
            ...
        }
    },
    {
        'stratifier': 'gender',
        'stratifier_value': 'male',
        'data': {
            'countnum': 16,
            'hobby': {'basketball': 12, 'cooking': 4},    # count of each hobby
            ...
        }
    },
    {
        'stratifier': 'gender',
        'stratifier_value': 'female',
        'data': {
            'countnum': 10,
            ...
        }
    }
```

# Save a User Attribute

If your component will be modifying the user attributes, follow the schema below in order to ensure compatibility across components and the DynamoDB tables.

**If you would like to add another attribute to the schema, update the page here so that everyone knows what the format is.**

Attribute names and attribute values should be all lowercase and cannot contain white space, instead use an underscore (_).

The current User Attributes schema is:
```
{
    "favorite": {
        "movie": list,
        "movie_genre": list,
        "actor": list,
        "actress": list,
        "book": list,
        "book_genre": list,
        "author": list,
        "tv_show": list,
        "food": list,
        "song": list,
        "music_genre": list,
        "artist": list,
        "animal": list,
        "pet": list,
        "city": list
    },
    "hobby": list,
    "like": list,
    "dislike": list,
    "username": str,
    "gender": str
}
```

### Examples

```
{"username": "jane"}

{"favorite": {"food": ["pasta"], "tv_show": ["big_bang_theory"]} }

{ "hobby": ["cooking"]}
```

### Example of Response Generator Return Value

```
return 
{
   "response": "<response>",
   "user_attributes":
      {
         "favorite": {"food": ["pasta"], "tv_show": ["big_bang_theory"]},
         "gender": "female"
      },
   "context_manager":
      {
         ...
      },
   "score": <float value between 0 and 1>
}
```

# Retrieve a User Attribute

When following the instructions [here](https://docs.google.com/document/d/1xQu2Hfs6YaWmSmc6TXL5teSnQglWz1lbmna8xSqMbbg/edit#heading=h.4ps29a4kgqwx) to add a new module, you can send user attributes for the current user to a remote module by specifying the input_user_attribute_keys. They will be available as part of the `msg` dictionary sent to the remote module. An example is shown below: 

```
<name_of_module_in_uppercase> = {
    'name': "<name_of_module>",
    'class': "<name_of_class>",
    'url': ServiceURLLoader.get_url_for_module("<name_of_module>"),
    'context_manager_keys': ['text', 'response'],
    'input_user_attribute_keys': ['username'],
    'history_turns': 1
}


```

# Retrieve a Global User Attribute

There is an API to access the GlobalUserTable and its stored information. 

Currently, you can retrieve global information based on usernames and genders (e.g. stratifiers: 'username', 'gender').

To use it in a remote module (assuming history turns is set to 1 in emora.py configuration):

1. Copy the GlobalUserTableAccessor.py file in emorav2/API into your app/ directory
2. Add ```boto3``` and ```botocore``` to the ```requirements.txt``` file in your app/ directory
3. Add ```global_user_table_name``` to ```context_manager_keys``` field of your configuration in ```emora.py```
4. Add ```from GlobalUserTableAccessor import GlobalUserTableAccessor``` to your remote module python script
5. Retrieve a global user attribute by using the following format. If no item is found matching your request specifications, ```None``` is returned:
   
    ```
    global_user_table = msg['global_user_table_name'][0]
    request_specifications = {"stratifier": <fill_in>, "stratifier_value": <fill_in>}
    GlobalUserTableAccessor.get_item(global_user_table, request_specifications)
    ```

   **Detailed Example:**
     
    ```
    request_specifications = {"stratifier":"username", "stratifier_value": "jane"} 
    GlobalUserTableAccessor.get_item(global_user_table, request_specifications)
    ``` 

    returns all global attribute information associated with the username jane:

```
{
    'stratifier': 'username',
    'stratifier_value': 'jane',  
    'data': {
        'dislike': {}, 
        'num_count': 1, 
        'occupation': {}, 
        'hobby': {'cooking': 1, 'pottery': 1},
        'like': {}, 
        'favorite': 
        {
            'actor': {}, 
            'actress': {}, 
            'animal': {}, 
            'artist': {}, 
            'author': {}, 
            'basketball_player': {}, 
            'book': {}, 
            'book_genre': {}, 
            'city': {}, 
            'food': {}, 
            'movie': {'star_wars': 1}, 
            'movie_genre': {}, 
            'music_genre': {}, 
            'pet': {}, 
            'song': {}, 
            'sport': {}, 
            'tv_show': {}
        } 
    }
}
```

   **More Examples:**
    
    request_specifications = {"stratifier":"username", "stratifier_value": "david"} 
    GlobalUserTableAccessor.get_item(global_user_table, request_specifications)

    request_specifications = {"stratifier":"gender", "stratifier_value": "male"} 
    GlobalUserTableAccessor.get_item(global_user_table, request_specifications)

