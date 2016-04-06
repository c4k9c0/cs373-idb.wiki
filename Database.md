###Introduction

In part one of our project, we mined all of the data. For more information look at our [data scraping](https://github.com/c4k9c0/cs373-idb/wiki/Data-Scrapping) page. In short we created a JSON to hold data for each model. These JSONs are stored in the ```/app``` folder allowing ```initialize_db``` to easily access them. We divided our database code into three files: ```idb.py```, ```db.py```, and ```initializing_db.py```.Each file has its own set of responsibilities. These three files work together to accomplish two primary goals: connecting to the database and populating the database.

####Connecting to the Database
In order to populate the database, you must first connect to it. This is the role of ```db.py```. We used SQLAlchemy to connect to our back-end database. SQLAlchemy requires a URI so it knows which database to connect to. On ```lines 8-14``` we create the URI based on the environment variables we created using [Docker](https://github.com/c4k9c0/cs373-idb/wiki/Docker). We store this URI in the variable ```SQLALCHEMY_DATABASE_URI```. 

Before we create our connection we must create a Flask app and a Manager for that app on ```lines 18 and 24```. The manager will allow us to issue commands from the terminal to our connection later in this report. After we create these two things, we are ready to establish a connection. This is done on ```line 26``` by creating an instance of the SQLAlchemy class and storing it in the db variable. This variable will be paramount in communicating with our database later on. 

####Populating the Database
Now that we have established a connection, we are ready to insert rows into our database's tables. This is the role of ```initilize_db.py```. For each Model in models.py there is a function responsible for inserting all the records for that model into the database. This process is started in the ```create_nfl_db``` function. In order to keep the database uncluttered we first drop all the old tables, then recreate them. This is handled on ```lines 56 and 57``` by calling ```db.drop_all()``` and ```db.create_all()```. It is important to note that the ```db``` variable is the one we created above.

With a clean database, we are now ready to insert rows. Teams are read from the ```all_teams JSON``` and inserting into the database first. This is because teams themselves have no foreign keys, but other models have foreign keys related to team's id. Each Team object is added to the ```db.session``` and then committed using the ```db.session.commit()``` function. Once all the teams are inserted, players are inserted. Players are inserted second because they have a foreign key that relates them to a team. Players are read from the ```players JSON``` and inserted into the database. After players and teams are inserted, crimes can be inserted. Crimes are inserted last because they have foreign keys that relate them to both players and teams. The players and teams need to be created for these foreign keys to be populated correctly. Crimes are read from the ```crimes JSON``` and inserted into the database.

####Putting it All Together

Earlier we created a Manager object. In ```idb.py``` we create a manager command called ```create_db```. This command calls ```create_nfl_db()```. Because ```create_db``` is a manager command, we can call it from the terminal.
