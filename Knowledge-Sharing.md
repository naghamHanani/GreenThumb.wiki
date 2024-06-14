### POST /knowledge/rate
   `{  `  
        `"knowledgeId": "Knowledge ID",  `  
        `"rating":"1-5"  `  
   `}`    
   This enables the user to rate knowledges on a scale from 1 to 5 using the knowledgeId and a rate. After the rating is stored in the ratings table, the 
   previous summation of total_ratings for a knowledge is fetched and the new rating is added to it divided by the total number of ratings, that's how we 
   get the average ratings. The user has to add their authentication token to the header, and a user cannot rate his own shared knowledge.
### GET /knowledge/search/?query={q}
   This request allows users to search for knowledge entries containing the specified query. The query parameter is used to perform a fuzzy search using 
   the Fuse.js library. The response returns an array of knowledge entries that match the search query, including their title, content, and author. The 
   user has to add their authentication token to the header.