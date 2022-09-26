# SuperHeroes Challenge

* This repository was created in order to present the challenge of an API with information regarding SuperHeroes.
* When executing the .sh file within the project, the system executes some migrations where a table called SuperHeros is created, within it the data from the superheros.csv file that is located in the exercise/public/csv folder is imported .
* For that function, create a new artisan command called superheros:insert that opens the .csv file and then saves the fields with an array of shards up to a limit of 500 records at a time in order to optimize the load for the heavier file.

