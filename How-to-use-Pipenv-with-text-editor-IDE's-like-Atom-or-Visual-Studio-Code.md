In this example, we will be using Visual Studio Code.

Installing Pipenv:
1. Open you computers CLI
2. Enter pip install pipenv

Cloning a repo that has a pipenv (pipfile):
1. Go to the directory where you would like to clone the repo.
![](https://gyazo.com/ec711cfc1ca9878daa8b153320b5a7c9)
![sd](gyazo.com/ec711cfc1ca9878daa8b153320b5a7c9)

2. git clone 'project_name'
![](https://gyazo.com/f26a8d2df46270a2108f2f5341cd4a10)
3. pipenv install (This will look into the pipfile and install all the dependencies and library's). NOTE: This creates the virtual environment on your local computer.
![](https://gyazo.com/34edb46e3bb1603499ab149cb1d8b914)
4. run 'pipenv shell' to launch the virtual environment. Launching the environment will point all the library's to the virtual environment. If you do not launch the venv then you will get missing import errors. NOTE: you must always launch the environment when you restart your computer.
![](https://gyazo.com/a98d13714d6c590d0e80558218fc9a08)