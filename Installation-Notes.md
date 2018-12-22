## updated and upgraded
sudo apt-get update

sudo apt-get upgrade

sudo apt-get upgrade --fix-missing

## installed git
sudo apt-get install git

## install virtualenv
sudo apt-get install python-virtualenv

## create the virtual environment
mkdir webpi
cd webpi
virtualenv venv

## Deactivate
deactivate

# Install Flask
## Just in Virtual Environment

source bin/activate

pip install Flask

pip install bluepy

deactivate

## Leave it Running and be able to connect to it later

sudo apt-get install screen

screen

to exit : ctrl a then d

to resume : screen -r

## creating api services

sudo pip install flask_restful