# How to setup dev environment


## install `poetry`
install `pipx` first,

`pip install pipx`
then put pipx into system PATH

`pipx install poetry`

`pipx ensurepath` <- this would add poetry into system path

then run `./tool/initEnv.bat`

[pipx-installation](https://pipx.pypa.io/stable/installation/)

[poetry tutorial](https://blog.kyomind.tw/python-poetry/)

## setup token

go to discord developer portal get a bot token,
create `token.txt` under project root folder, paste token into it.

## run app

run `./tool/runApp.bat`