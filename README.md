# Fitness traking

This project aims to make an app to track fitness progress. It uses python/flask and a dll in C for math in the server, it uses a mysql database and there are two UI one to visualise data on graphs in JavaScript and the other one is a winforms app written in C# to modify and create accounts.  

This app works but keep in mind that it's a learning project so I won't come back to improve it and it's pretty bad at doing it's job.    
Sadly the C# interface has mostly been written by IA, I still understand it. "Why is it written by IA", you might ask yourself, it's because our teacher didn't give us a lot of time to make this project and I had .I ran out of time even if I worked really hard on it.

## Showcase

Javascript dashboard:
![dashboard](https://github.com/Jujulien45/Fitness-traking/blob/main/images/dashboard.png)

winforms data history:
![history](https://github.com/Jujulien45/Fitness-traking/blob/main/images/history.png)

winforms statistics.
![stats](https://github.com/Jujulien45/Fitness-traking/blob/main/images/stats.png)


## API docs

The api docs are [here](Flask_API/README.rst)

## setup the flask server

You need a python version installed to create a venv.

first step clone or fork the repo copy all the files on your machine.

To do so you need to have git and git large storage file and have run that once
`git lfs install`

Then at the root of the project.

Create the venv
`python -m venv .env`

Activate the venv
`.env/Scripts/Activate`

Install the requirements if you only need to run the server
`pip install -r requirements.txt`

Install the dev_requirements if you want to modify the project
`pip install -r dev_requirements.txt`


## Mysql database

Name it Tracker_Fitness.

Install xammp if not installed and import the "tracker_fitness.sql" database file.


## Run the server

Firstly you need the mysql database running with xammp and the python venv.
go to the root of the project and run
`python -m Flask_API.main`

Hooray ! You just lauched the flask server with the api.


## Run the C# winforms GUI

Firstly lauch the server/API.

Then launch the standalone executable at "Release/GUI.exe"


## Run the javascript dashboard

When the flask server is launched it will automatically host the dashboard at "localhost:5000/dashboard"

So just go there to run it.
