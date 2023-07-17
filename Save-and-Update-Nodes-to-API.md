# Save

# Update
## Computation

### Input ✅

can update computation.notes

```json
{
   "node":["Computation"],
   "updated_at":"2023-07-12T02:44:13.942095Z",
   "model_version":"1.0.0",
   "name":"my computation name",
   "type":"data_fit",
   "notes": "computation notes UPDATED"
}
```

### Input ✅

can update computation.notes with software

```json
{
    "node": ["Computation"],
    "updated_by": {
        "node": ["User"],
        "uid": "_:0x15f901"
    },
    "updated_at": "2023-07-12T02:57:39.943587Z",
    "model_version": "1.0.0",
    "name": "my computation name",
    "type": "analysis",
    "notes": "computation > software_configuration > software UPDATED",
    "software_configuration": [
        {"uuid": "37c2223a-164a-4ef7-b01f-4f6876fdf877"}
    ]
}
```

### Input ✅

can update computation.notes 

and has software_config with software

```json
{
    "node": [
        "Computation"
    ],
    "updated_by": {
        "node": ["User"],
        "uid": "_:0x15f901"
    },
    "updated_at": "2023-07-12T02:57:39.943587Z",
    "model_version": "1.0.0",
    "name": "my computation name",
    "type": "analysis",
    "notes": "these here are UPDATED NOTES BABY AGAINNNNN!!!!",
    "software_configuration": [
        {
            "uuid": "37c2223a-164a-4ef7-b01f-4f6876fdf877"
        }
    ]
}
```

---

## Steps

1. isolate the node that you want to update and remove all the outer layer things
    
    ```
    example: if you want to update experiment, 
    isolate it and remove outer layers of collection and project
    ```
    
2. strip `'created_at', 'created_by', 'uid', 'uuid'` from JSON 
    1. Otherwise, API will respond with: `Additional properties are not allowed ('created_at', 'created_by', 'uid', 'uuid' were unexpected) at path: /`
3. send request to get feedback on your updated
4. if you get a `Duplicate uuid: 5aa3f648-f27b-4478-a81c-fd64965e87bb provided`
    > I think some other errors might be solved with this as well, it solves most errors I think
    2. find the node and reduce it to just UUID
        1. From
        
        ```json
        "software":{
           "node":["Software"],
           "uid":"_:0x196205",
           "uuid":"5aa3f648-f27b-4478-a81c-fd64965e87bb"
        }
        ```
        
        To
        
        ```json
        "software": {
        	"uuid": "5aa3f648-f27b-4478-a81c-fd64965e87bb"
        }
        ```
        
    3. if this error pops up that it is not valid
        
        ```json
        {
          "uuid": "37c2223a-164a-4ef7-b01f-4f6876fdf877",
          "software": {
            "uuid": "5aa3f648-f27b-4478-a81c-fd64965e87bb"
          },
          "model_version": "1.0.0",
          "updated_at": "now()",
          "created_at": "now()"
        }
        ```
        is not valid under any of the given schemas 
        at path: properties/software_configuration/items"

        1. then remove that node from the JSON and save it separately 
    4.  
    
    ## Code Thoughts
    
    ```python
    def _prep_for_update():
    	# orchestrates the prep
    	# isolates the node to upload to API
    		# saves UUID because it will be needed later
    	# calls method to remove banned attributes from outermost layer of JSON
    	# send PATCH request to get feedback from API
    	# response = _send_patch_request(JSON, node_type, node_uuid)
    	# if error_message comes back
    		# check if the error message is `Additional properties are not allowed ...`
    		# turn the node that it has a problem with into a UUID and try again
    			# unallowed_node_uuid = _get_uuid_from_error_message(api_error_message)
    			# new_json = _convert_node_to_uuid(JSON, unallowed_node_uuid)
    	# if it has a problem again
    		# then remove that node altogether and try again
    
    	# alternatively, just isolate the node from top and bottom 
    	# and just send that to not bump into any issues with other nodes
    
    def _removed_banned_attributes(JSON: Dict) -> Dict:
    		banned_attributes = ["created_at", "created_by", "uid", "uuid"]
    		# remove banned attributes from the outermost layer of the JSON
    
    def _get_uuid_from_error_message(api_error_message) -> str:
    	# takes an API error message
    	# strips the UUID and returns that
    
    def _send_patch_request(JSON, node_type, node_uuid) -> Union[None, error_str]:
    	# creates an API endpoint
    		# host url/node_type/node_uuid
    	# make PATCH request
    		# if 200 return None and move on
    		# else get the error message from API and return it
    
    def _convert_node_to_uuid(JSON: Dict, unallowed_node_uuid: str) -> Dict:
    	# find the unallowed node within the JSON
    	# strip all field from the unallowed node except for UUID
    	# return the JSON
    ```