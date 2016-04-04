We divided our data into three models for this project: Team, Player, and Crime. Below is a brief description of each of our models and our UML diagram.

![UML](https://github.com/c4k9c0/cs373-idb/blob/master/UML.png)

#####Player

Our player model is used to store information about a NFL player, past and present. Below is a description of the fields player holds.

| Field                            | Description                          |
|:---------------------------------|:----------------------------------------|
| id                               | The primary key for the player record|
| name                             | The players first and last name|
| pos                          	   | The position the player plays|
| first_name           			   | The player's first name|
| last_name  					   | The player's last name|
| num_arrests                      | The total number of times a player has been arrested|
| last_arrest                      | The date of a player's last arrest|
| team_id						   | A Primary key in the teams table|
| team  						   | The actual team record that team_id references|

Players have both a relationship and a foriegn key relating them to teams. The relationship is lazy. This means that a player's team is loaded only after it is accessed. For example to get the player's team in SQLAlchemy you would need to type: ```<player>.team.<team_file>```. The foreign key that related player to team allows for joins to be preformed.

#####Crime

Our crime model is used to store information about the crimes NFL players commit. Below is a description of the fields crime holds.

| Field                            | Description                          |
|:---------------------------------|:----------------------------------------|
| id                               | The name of the player who committed the crime|
| date                         	   | The name of the crime committed|
| description                      | The position of the player who committed the crime|
| position                         | The date the player was arrested for the crime|
| outcome                          | The result the players encounter with police|
| category                         | A more detailed account of the players encouter with police|
| encounter                        | The result of the player being arrested|
| team_id                          | The result of the player being arrested|
| player_id                        | The result of the player being arrested|
| team                     	       | The result of the player being arrested|
| player                           | The result of the player being arrested|

Crimes have two relationships and two foreign keys. One set of relationships and keys are to relate crimes to players. The other set is to relate crimes to teams. Both of the relationships are lazy. Because crimes have two relationships, they are the most dependent. It is for this reason they are entered into the database last.

#####Team

Our team model is used to store information about NFL teams. Below is a description of the fields team holds.

| Field                            | Description                          |
|:---------------------------------|:----------------------------------------|
| id                               | The team's abbreviation|
| championships  				   | The number of Superbowls won|
| city                  		   | The city the team plays in|
| state                            | The state the team plays in|
| mascot				           | The symbol used to represent the team|
| division  					   | The conference the team plays in|
| championships  				   | The number of Superbowls won|

Teams have no relationships or foreign keys. They are the most independent of the three models. The other two models both reference a team record. It is for this reason that teams are put in the database first.
