# Node JS for Back end

## Set Up

### Create a folder for the project and open it
`mkdir "mycontacts-backend"` <br>
`cd "mycontacts-backend"`


### Initialise the project

inside the terminal write : 

`npm init`
package name : mycontacts-backend-api

version : (1.0.0) `hit enter`

descriiption : This is express project for my contacts backend api

entry point: server.js

test command: `hit enter` 

git repository: `hit enter` 

keywords: `hit enter` 

author: Matthieu Senou
licence: MIT


create a .gitignore file

add inside :
`/node_modules`

`.env`


create a file named: server.js


install Express js and nedemon

`npm install express`

`npm i -D nodemon


add scripts in the package.json


"start": "node server.js"

"dev": "nodemon server.js"