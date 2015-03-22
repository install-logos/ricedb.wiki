Basic Client API:

Package - A rice with metadata
* init - initialize with either a json file or with some string whose value is tbd which indicates package is already installed
* download - Downloads the package based on the url given in the JSON
* install - Installs a downloaded package by reading the metadata and calling swich_out and switch_in
* switch_in - Uses metadata to move the package's files to a specified directory
* switch_out - Finds the currently installed package and movet.zip', 'description': 'This is a sample of the description field.', 'name': 'linux repo 1'}
s it out, asking user to register it as a local rice if the config files are not part of a valid package

Render - An instance of the ncurses interface for selecting/searching for rices
* init - nothing, optional path to the w3m binary
* loop - Loop, checking for user input and rendering results if recieved

Query - A search to the server specified in ~/.rdb/conf
* init - a query name, currently an id, used to search the server
* get_results - get the query results as a list of JSON's