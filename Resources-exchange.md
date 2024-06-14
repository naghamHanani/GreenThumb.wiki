## These requests allow users to exchange and share gardening resources, such
as tools, seeds, compost, and surplus produce, and reducing waste. A user can add the resources they have to the system with their ID and the availability of this resource, other users can see the resources but can only delete and update resources that they own.

* ### GET /resources 
  This request returns all the resources in the database. Doesn't require login or certain roles.

* ### GET /resources/{:id}
  This request retrieves the resource of the id provided.

* ### DELETE /resources/{:id}
  This request deletes the resource with the given id, but the user has to be the owner of the user or an admin in the system.

* ### PATCH /resources/{:id}
  This request updates certain fields of a resource by sending its id, it requires an authenitication token in the header to check if the user is the 
  owner of this resource or if it's an admin, if it's neither it doesn't allow him to update this resource. The fields to update and their new values are 
  in the request body.



 


