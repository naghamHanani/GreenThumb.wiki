## These requests  It helps to obtain funding for the garden by making advertisements for the products of specific companies
1. ### GET /local
   This request gets all the LocalPartnership from the table
2. ### GET /Local/:{id}
   This request gets a specific Local Partnership from the table using the entered `id`  
3. ### POST /Local
   `{`  
   `"FieldName1":"FieldValue1",`  
   `"FieldNameN":"FieldNameN"`  
   `}`  
   This request inserts a new Local Partnernship into the table using the values entered by the user in JSON format .
4. ### DELETE /Local/:{id}
   This request enables the Admin to delete the Local Partnership by entering his `id`. The Admin has to add their authentication token to the header.
5. ### PATCH /Local/:{id}
   `{`  
   `"FieldName1":"FieldValue1",`  
   `"FieldNameN":"FieldNameN"`  
   `}`  
   This request enables the Admin to update the Local by enter his id. The Admin has to add their authentication token to the header.


