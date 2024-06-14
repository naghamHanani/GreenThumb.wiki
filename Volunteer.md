# These requests help to have an activity for these gardens by let the volunteer share in it and saving time  for farmers .


***
# 1-GET /Volunteer
## This request get all the volunteer from the table
# 2-GET /Volunteer/:{id}
## This request get a specific volunteer from the table by enter the id of volunteer
# 3-POST /Volunteer
{  
"id": "volunteer ID",  
"AID": "activity ID", 
"Name":"Volunteer name"  
}
## This request add new volunteer to the table the user adds the fields and their values in the body in JSON format .

# 4-DELETE /Volunteer/:{id}
## This request enables the Admin to delete the activity by enter his id. The Admin has to add their authentication token to the header.
# 5- PATCH/Volunteer/:{id}
{  
"id": "volunteer ID",  
"AID": "activity ID", 
"Name":"Volunteer name"  
}
## This request enables the Admin to update the Volunteer by enter his id. The Admin has to add their authentication token to the header.


# 6-GET /Events
## This request get all the Events from the table
# 7-GET /Events/:{id}
## This request get a specific Events from the table by enter the id of Events
# 8-POST /Volunteer
{  
"ActivityName":"activityname",
"Period_of_time":"time",
"gardenID":"gardenid",
"Event_manage_id":"idManager",
"AID": "activity ID", 
 
}
## This request add new activity to the table the activity adds the fields and their values in the body in JSON format .

# 9-DELETE /Events/:{id}
## This request enables the Admin to delete the activity by enter his id. The Admin has to add their authentication token to the header.
# 10- PATCH/Events/:{id}
{  
"ActivityName":"activityname",
"Period_of_time":"time",
"gardenID":"gardenid",
"Event_manage_id":"idManager",
"AID": "activity ID", 
}
## This request enables the Admin to update the Avtivity by enter his id. The Admin has to add their authentication token to the header.

