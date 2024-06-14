## These requests help users keep track of community gardens, including their locations, available plots, and specific growing conditions (sunlight, soil type, etc.), allowing them to find and join local gardening initiatives.


***

* ### GET /community-gardens
  This request retrieves all the community gardens stored in the database.

* ### POST /community-gardens
  Creates a new garden , the user adds the feilds and their values in the body in JSON format.

* ### PUT /community-gardens/{:id}
  Edits certain fields of the garden with the id in the request parameter

* ### DELETE /community-gardens/{:id}
  Deletes the garden with the id, authorization required for role checking.