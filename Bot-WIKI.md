# How to setup dev environment


## install `poetry`
install `pipx` first,

[pipx-installation](https://pipx.pypa.io/stable/installation/)

`pip install pipx`
then put pipx into system PATH

`pipx install poetry`

then run `./tool/initEnv.bat`

[poetry tutorial](https://blog.kyomind.tw/python-poetry/)

## setup token

go discord developer portal get a bot token,
create `token.txt` under project root folder, paste token into it.

## run app

run `./tool/runApp.bat`