# Overview

There are two DynamoDB tables for housing user attribute information.
* UserTable(Beta): Stores the attributes identified for each individual user, persistent across turns and conversations
* GlobalUserTable(Beta): Stores the summary statistics of attributes for users, stratified by name and gender. These statistics are updated in real-time during the conversations.
 
### Example User Table Record(s)
```
    {
        user_id:
        name: "james"
        gender: "male"
        favorite: { "book": ["harry_potter"] }
        hobby: ["video_games", "reading"]
    },
    {
        user_id:
        name: "sally"
        gender: "female"
        favorite: { "food": ["cookies"], "movie": ["alice_in_wonderland"] }
        hobby: ["cooking"]
    },
    ...
```
### Example Global User Table Record(s) 
```
    {
        'stratifier': 'name',
        'stratifier_value': 'james',
        'num_count': 4,
        'hobby': {'basketball': 3, 'cooking': 1},    # count of each hobby
        ...
    },
    {
        'stratifier': 'gender',
        'stratifier_value': 'male',
        'num_count': 16,
        'hobby': {'basketball': 12, 'cooking': 4},    # count of each hobby
        ...
    },
    {
        'stratifier': 'gender',
        'stratifier_value': 'female',
        'num_count': 10,
        ...
    }
```

# Save a User Attribute

If your component will be modifying the user attributes, follow the schema below in order to ensure compatibility across components and the DynamoDB tables.

If you would like to add another attribute to the schema, open an issue on Github and assign it to sfillwo. The schema will be appropriately updated so that the new attribute will get accurately saved to DynamoDB.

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
    "name": str,
    "gender": str
}
```

### Examples

```
{"name": "jane"}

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
      }
}
```
# Retrieve a Global User Attribute

There is an API to access the GlobalUserTable and its stored information. 

To use it in a remote module:

1. Copy the GlobalUserTableAccessor.py file in emorav2/API into your app/ directory
2. Add ```global_user_table_name``` to ```context_manager_keys``` field of your configuration in emora.py
3. Add ```from GlobalUserTableAccessor import GlobalUserTableAccessor``` to your remote module python script
4. Retrieve a global user attribute by using the format:
   
    ```GlobalUserTableAccessor.get_item(msg['global_user_table_name'], {"stratifier": <fill_in>, "stratifier_value": <fill_in>})```

   Example: ```GlobalUserTableAccessor.get_item(msg['global_user_table_name'], {"stratifier":"name", "stratifier_value": "jane"})``` returns ``` <fill> ```


***

### INFORMATION PURPOSES ONLY

***

### Updating User Attribute Schema
**Handled by a single person, don't run this script**


* There is a script (emorav2/update_user_attribute_tables.py) which will update existing records in the GlobalUserTable and GlobalUserTableBeta.
    * Useful for when we want to store new attributes about users, without losing already stored information.

**Usage Instructions:**
1. Modify update_attributes to contain the new attributes to add.
    1. Currently works for adding single-level new attribute (i.e. "favorite" already exists and want to add new category to it of "sport"). 
    2. If we need to add a brand new multi-level nested dictionary, will need to update script (i.e. "own" doesn't exist and want to add category "car")
2. Also need to update user_attributes_manager global_template to include the newly added attributes too!
