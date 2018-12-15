screen

to exit : ctrl a then d

to resume : screen -r

cd ~/webpi

git pull origin master

. venv/bin/activate

export FLASK_APP=webpi

export FLASK_ENV=development

pip install -e .

flask run --host=0.0.0.0

control c

deactivate