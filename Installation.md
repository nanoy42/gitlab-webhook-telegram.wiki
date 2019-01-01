## Manual install
To install the project manually, you need to clone this repository and install the requirements with the command 
```pip3 install -r requirements.txt```
Then you need to make a copy of the 3 json files : foo.example.json into foo.json and fill up the information.
If you want to configure your projects and chats using telegram, you just need to edit the config.json file, otherwise, you need to edit the 3 files.
### Create a telegram bot
First things first, you need to create a telegram bot. It is done with the botFather telegram bot. More information on this [page](https://core.telegram.org/bots#3-how-do-i-create-a-bot). 
### Fill the config.json file
The config.json file need the following information : 
* `configure-by-telegram` : true or false. If you the setting is true, you will be able to verify you chat, and add project by interacting with the bot, otherwise, you will need to fill the json files by yourself.
* `port` : the port on which the http server will be running
* `telegram-token` : the token of your bot, given by the botFather
* `passphrase` : a passphrase to verify a chat
* `gitlab-projects` : an array of dictionaries : `gitlab-projects: [{"name": "Pretty name of your project", "token": "A token that will be given to gitlab too"}]

### Fill the verfied_chats.json file
Array of id (chats id). The bot will not speak with unverified chats.

### Fill the chats_projects.json file
This file use the following structure
```
{
  "token of your project" : [list of chats id you want to send message for this project]
}
```

### Configure gitlab
On your project, go to settings->integrations. The URL is your domain name server or ip and you need to add the port. You also need to give the token of your project.

### Start using the server
* To start the server : `python3 main.py start`
* To stop the server : `python3 main.py stop`
* To restart the server : `python3 main.py restart`
* To launch the server without daemon : `python3 main.py test`
* To display the version : `python3 main.py -v` or `python3 main.py --version`
* To display the help screen : `python3 main.py -h`

## Install with pip
Work in progress
