# Important Issues Related to the Practice Application
* [#73](https://github.com/bounswe/bounswe2023group3/issues/73): I made some research and I decided to develop a meal app where people make reviews about dishes.
* [#74](https://github.com/bounswe/bounswe2023group3/issues/74): I added some unit tests.

# Third-Party URIs
I decided to use [The Meal Db](https://www.themealdb.com/api.php). It includes many meals from many different areas, their photographs, and their instructions. I used getRandomMeal functionality of the external API. It fetches a random meal from the database. I used test apikey that is 1.

# API Functions
I implemented 2 GET and 1 POST api calls. One of the GET call is /meal/getRandomMeal endpoint fetches a random meal from the external api. Another GET api call is /meal/reviews endpoint fetches the reviews that is sent through the post request. POST api call is /meal/reviews/ endpoint is used for sending reviews to the local database through form that includes name of the user, name of the mail and the review.

# Unit Tests
<img width="1440" alt="Ekran Resmi 2023-05-12 ÖS 11 17 44" src="https://github.com/bounswe/bounswe2023group3/assets/77202451/187fa256-9648-42c5-b184-b306e368374b">
<img width="1433" alt="Ekran Resmi 2023-05-12 ÖS 11 35 22" src="https://github.com/bounswe/bounswe2023group3/assets/77202451/a735eb93-e85e-44a0-ba28-ef12d007ad26">
<img width="1434" alt="Ekran Resmi 2023-05-12 ÖS 11 35 55" src="https://github.com/bounswe/bounswe2023group3/assets/77202451/f66d312a-c40e-4c4f-87ea-1fbad207fb35">
<img width="1436" alt="Ekran Resmi 2023-05-12 ÖS 11 36 13" src="https://github.com/bounswe/bounswe2023group3/assets/77202451/5f6e8bd8-65b2-4064-8df7-9aa3f9faab4d">
I wrote unit tests for 3 different functions and swagger documentation.


# Sample Calls
<img width="1055" alt="Ekran Resmi 2023-05-12 ÖS 11 23 45" src="https://github.com/bounswe/bounswe2023group3/assets/77202451/e0c7484d-95f2-43c3-a0c8-44811c8505e0">
<img width="1062" alt="Ekran Resmi 2023-05-12 ÖS 11 25 33" src="https://github.com/bounswe/bounswe2023group3/assets/77202451/7751c880-793b-45f9-8ea9-2d3654d4bcc3">
<img width="1061" alt="Ekran Resmi 2023-05-12 ÖS 11 25 40" src="https://github.com/bounswe/bounswe2023group3/assets/77202451/db4b4cdc-d2c3-43cb-847d-2d27be2f84db">

# My Contributions
* I created my practice app and endpoints. 
* I added unit tests for my endpoints. 
* I setup swagger documentation to the practice app of my group.
* I took notes of our meetings about practice app and published them.

# Challenges
I've developed backend before in other languages such as JavaScript and C# but I've never developed in Python and Django is little bit different from the frameworks I used before. The process of learning and implementing Django is little difficult. Also I have too little experience in frontend development and creating user interface is challenging for me.