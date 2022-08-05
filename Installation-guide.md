# Prequsites
 - Some form of a mySQL installation or a docker installation.
 - python installed


# Creation of the docker container
If you decide to use a docker container my reccomended way is to simply execute the following command:

**"docker run --name SampleDB -p3306:3306 -e MYSQL_ROOT_PASSWORD=password -d mysql:latest"**

Name and password can obviously be changed. Beware that the config data should also be changed in the "db_config.csv" (Not secure I know, but it's just for testing purposes anyway!)

# Creation of the sample database
After you have your docker container, or mysql running there is nothing left to do but to run the "ImportDatabase.py" script inside the "CreateSampleDB" folder. This will create the sample database from the multiple data (.csv) files also contained within that folder.

# First app start
When you first start the app through visual studio, the app will not be able to start up, because the db_config.csv is not placed in the correct path. That is due to the fact, that the app is not a real windows app (.exe) but still opened through a IDE. So on startup you will encounter an error, that the "db_config.csv" is not found in folder "xyz" (should be some bin\debug or bin\release folder). To fix this just move the file there.