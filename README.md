# Fitness tracking

This project aims to make an app to track fitness progress. It uses python/flask and a DLL in C for math in the server, it uses a MYSQL database and there are two UI one to visualize data on graphs in JavaScript and the other one is a win-forms app written in C# to modify and create accounts.  

This app works but keep in mind that it's a learning project so I won't come back to improve it and it's pretty bad at doing it's job.      
Sadly the C# interface has mostly been written by IA, I still understand it. "Why is it written by IA", you might ask yourself, it's because our teacher didn't give us a lot of time to make this project and I had to learn a lot of things that we weren't taught during classes. I ran out of time even after working really hard on it. So I chose to use IA which was allowed and advised by our teacher. Still, this project was a lot of fun and I learned so many things !

## Showcase

JavaScript dashboard:
![dashboard](https://github.com/Jujulien45/Fitness-traking/blob/main/images/dashboard.png)

win-forms data history:
![history](https://github.com/Jujulien45/Fitness-traking/blob/main/images/history.png)

win-forms statistics.
![stats](https://github.com/Jujulien45/Fitness-traking/blob/main/images/stats.png)


## API docs

The API docs are [here](Flask_API/README.rst)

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


## MYSQL database

Name it Tracker_Fitness.

Install XAMPP if not installed and import the "tracker_fitness.sql" database file.


## Run the server

Firstly you need the MYSQL database running with XAMPP and the python venv.
go to the root of the project and run
`python -m Flask_API.main`

Hooray ! You just launched the flask server with the API.


## Run the C# win_forms GUI

Firstly launch the server/API.

Then launch the standalone executable at "Release/GUI.exe"


## Run the JavaScript dashboard

When the flask server is launched it will automatically host the dashboard at "localhost:5000/dashboard"

So just go there to run it.
