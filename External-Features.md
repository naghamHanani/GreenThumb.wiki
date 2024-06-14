# Trefle API for searching plants

* ### GET /trefle/{:q} 
  This request allows the user to connect to the Trefle dataset and search for a plant using a general query added in the request parameter.
  The user has to log in into the system but doesn't have to handle logging into the Trefle website.

* ### GET /trefle/plants/{:id}
  This request returns a certain plant from the Trefle plants by entering its id, the user has to add their authentication token to the header. This retuns 
  information about the certain plant.

  
***
# Weather API for fethching weather

* ### GET /waeather/?city={c}
  This request enables users to retrieve current weather data for a specific city. By providing the city parameter in the query, users can specify the 
  location for which they want to fetch weather information. The request utilizes the Weather API to access real-time weather data. Upon successful 
  execution, the response includes details such as the city name, region, country, local time, temperature, humidity, and current weather conditions.

***
# Fuse.js AI for fuzzy search
* ### GET /knowledge/search/?query={q}
   This request allows users to search for knowledge entries containing the specified query. The query parameter is used to perform a fuzzy search 
   using the Fuse.js library. The response returns an array of knowledge entries that match the search query, including their title, content, and 
   author. The user has to add their authentication token to the header.