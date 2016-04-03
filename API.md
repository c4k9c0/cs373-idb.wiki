Our API is documented in depth [here](http://docs.nflarrests.apiary.io/#reference). We divided our API to serve each of our three pillars of content: Players, Crimes, and Teams. Each pillar has two endpoints. One endpoint serves a JSON that contains all the tuples for a pillar. The other endpoint allows the user of the API to restrict the tuples returned in the JSON based on the tuple’s name attribute. In addition to the two common endpoints, Crimes has two additional endpoints. They allow a user to group crimes by player name and team name. Below is a quick overview of our API.

| API Call                         | Returns                          |
|:---------------------------------|:----------------------------------------|
| /teams                           | JSON listing all the teams in alphabetic order|
| /teams/**name**                  | JSON that contains the information for the team that matches **name**|
| /crimes                          | JSON listing all players and the crimes they committed|
| /crimes/**crime_name**           | JSON that contains information about players who have committed a crime that matches **crime_name**|
| /crimes/player/**player_name**   | JSON that contains information about the crimes for the **player_name** with the most recent crimes listed first|
| /crimes/team/**team_name**       | JSON that contains all the players and their crimes for a **team_name**| 
| /players                         | JSON listing every player in the NFL who has committed a crime since 2000|
| /players/**name**                | JSON that contains information about a player that matches **name**|
