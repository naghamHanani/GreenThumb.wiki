### GET /knowledge/search/?query={q}
   This request allows users to search for knowledge entries containing the specified query. The query parameter is used to perform a fuzzy search using 
   the Fuse.js library. The response returns an array of knowledge entries that match the search query, including their title, content, and author. The 
   user has to add their authentication token to the header.