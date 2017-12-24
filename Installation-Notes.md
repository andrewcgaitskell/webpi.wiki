started with raspian lite NOOBS_lite_v2_4

## updated and upgraded
sudo apt-get update

sudo apt-get upgrade

sudo apt-get upgrade --fix-missing

## installed git
sudo apt-get install git

## install pip (Python 2.7)
sudo apt-get install python-pip

## install virtualenv
sudo apt-get install python-virtualenv

## create the virtual environment
mkdir myproject
cd myproject
virtualenv venv

## Activate the venv
_pi@webpi:~/webpi/myproject $_ **. venv/bin/activate**

## Deactivate
deactivate

# Install Flask

## System Wide

sudo pip install Flask

## Just in Virtual Environment

. venv/bin/activate

pip install Flask

deactivate

## Leave it Running and be able to connect to it later

sudo apt-get install screen

screen

to exit : ctrl a then d

to resume : screen -r

## creating api services

sudo pip install flask_restful