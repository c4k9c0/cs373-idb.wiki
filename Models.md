We divided our data into three models for this project: Team, Player, and Crime. Below is a brief description of each of our models and our UML diagram.

![UML](https://github.com/c4k9c0/cs373-idb/blob/master/UML.pdf)

#####Player

Our player model is used to store information about a NFL player, past and present. Below is a description of the fields player holds.

| Field                            | Description                          |
|:---------------------------------|:----------------------------------------|
| Name                            | The players first and last name|
| Team                  | The last team a player played for|
| Position                          | The position a player plays|
| Arrests           | The number of times a player has been arrested|
| Last Arrest  | The data of the players last arrest|

#####Crime

Our crime model is used to store information about the crimes NFL players commit. Below is a description of the fields crime holds.

| Field                            | Description                          |
|:---------------------------------|:----------------------------------------|
| Name                            | The name of the player who committed the crime|
| Category                  | The name of the crime committed|
| Position                          | The position of the player who committed the crime|
| Date           | The date the player was arrested for the crime|
| Encounter  | The result the players encounter with police|
| Description  | A more detailed account of the players encouter with police|
| Outcome  | The result of the player being arrested|

#####Team

Our team model is used to store information about NFL teams. Below is a description of the fields team holds.

| Field                            | Description                          |
|:---------------------------------|:----------------------------------------|
| Name                            | The team's abbreviation|
| City                  | The city the team plays in|
| State                          | The state the team plays in|
| Mascot           | The symbol used to represent the team|
| Division  | The conference the team plays in|
| Championships  | The number of Superbowls won|
