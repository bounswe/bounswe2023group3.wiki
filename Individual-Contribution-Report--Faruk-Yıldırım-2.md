# Related Issues
[#66](https://github.com/bounswe/bounswe2023group3/issues/66)
[#67](https://github.com/bounswe/bounswe2023group3/issues/67)
[#81](https://github.com/bounswe/bounswe2023group3/issues/81)
[#89](https://github.com/bounswe/bounswe2023group3/issues/89)
# Utilized APIs
I used [perspective](https://perspectiveapi.com/). It provides a probability score to a text input for being harmful based on an ai language model. 
here is the [developer page](https://developers.perspectiveapi.com/s/?language=en_US). 
# Created API
my apps name is commentVerification. Its basic functionality is described [here](https://github.com/bounswe/bounswe2023group3/wiki/Milestone-2-Report#131-commentVerification). here its [link](http://13.50.251.248:8000/commentVerification/)
# Description of Unit Tests
My unit tests are not well descriptive it was because of the same reason I will be mentioning below. I just tested them roughly.
# Sample Calls
My APIs request and response are based on an html file. At some point I realized that was not the best approach but too late. tried to adapt it to be usable with curl commands, but ı was not able to convert my front end such that it sends a formatted json requests to my API. therefore I leave my backend as it is. But you can try it out with web page.
# Challenges
The hardest part for me was preparing swagger since I didn't implemented my back-end to receive and return good formatted json responses. For that reason, I couldn't complete the swagger documentation for the POST request of the moderate_comment endpoint. 