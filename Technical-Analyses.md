# Tech Analyses
This section of the wiki describes several technical research and practices. From using a code editor to customizing ones Terminal.
The Tech analyses is a part of the project that lets one proof it understands the principles of the techniques used throughout the course.

- [JavaScript](#javascript)
  * [What is JavaScript](#what-is-javascript)
  * [Why do we use JavaScript](#why-do-we-use-javascript)
  * [Threading](#threading)
  * [Client-Side](#client-side)
  * [Server-Side](#server-side)
    + [Advantages](#advantages)
    + [Disadvantages](#disadvantages)
  * [Alternatives](#alternatives)
  * [Sources:](#sources-)
- [Node.JS](#nodejs)
  * [What is Node.JS?](#what-is-nodejs-)
  * [Why do we use Node.JS?](#why-do-we-use-nodejs-)
  * [Engine](#engine)
  * [Install Node.JS](#install-nodejs)
- [NPM](#npm)
  * [What is NPM?](#what-is-npm-)
  * [Why do we use NPM?](#why-do-we-use-npm-)
  * [Installing NPM](#installing-npm)
  * [Installing Packages (dependencies).JSON](#installing-packages--dependencies-json)
  * [Updating Dependencies](#updating-dependencies)
  * [Alternatives](#alternatives-1)
- [Express.JS](#expressjs)
  * [What is Express.JS](#what-is-expressjs)
  * [Why do we use Express.JS](#why-do-we-use-expressjs)
  * [Installing Express](#installing-express)
  * [Routing](#routing)
  * [Pro's and Con's of Express](#pro-s-and-con-s-of-express)
  * [Add new functionalities](#add-new-functionalities)
  * [Alternatives](#alternatives-2)
- [Templating](#templating)
  * [What is Templating](#what-is-templating)
  * [Views and Partials](#views-and-partials)
  * [Including](#including)
  * [Why do we use Templating](#why-do-we-use-templating)
  * [EJS](#ejs)
  * [Start Using EJS](#start-using-ejs)
    + [Pro's Con's](#pro-s-con-s)
  * [Other Templating Engines](#other-templating-engines)
- [MongoDB](#mongodb)
  * [What is MongoDB](#what-is-mongodb)
  * [Why do we use MongoDB](#why-do-we-use-mongodb)
  * [Install MongoDB](#install-mongodb)
  * [How to use MongoDB](#how-to-use-mongodb)
  * [Include MongoDB in Express](#include-mongodb-in-express)
  * [Pro's and Con's of MongoDB](#pro-s-and-con-s-of-mongodb)
  * [Alternatives](#alternatives-3)
- [Linters](#linters)
  * [What is a Linter](#what-is-a-linter)
  * [Why do we use Linters](#why-do-we-use-linters)
  * [Popular JavaScript Linters](#popular-javascript-linters)
    + [EsLint](#eslint)
    + [JsLint](#jslint)
    + [JsHint](#jshint)
    + [JSCS](#jscs)
  * [Popular CSS Linters](#popular-css-linters)
    + [CSSLint](#csslint)
    + [StyleLint](#stylelint)
    + [CSSNano](#cssnano)
    + [Dirty Markup](#dirty-markup)
- [Terminal (shell)](#terminal--shell-)
  * [What is the Terminal](#what-is-the-terminal)
  * [Why do we use the Terminal](#why-do-we-use-the-terminal)
  * [Bash](#bash)
  * [Theme](#theme)
- [GIT](#git)
  * [What is GIT](#what-is-git)
  * [Why do we use GIT](#why-do-we-use-git)
  * [Forks](#forks)
  * [Issues](#issues)
  * [Commit](#commit)
  * [Push](#push)
  * [GitHub](#github)
  * [GitHub Desktop](#github-desktop)
- [Code Editors](#code-editors)
  * [What is a Code Editor](#what-is-a-code-editor)
  * [Why do we use a Code Editor](#why-do-we-use-a-code-editor)
  * [Visual Studio Code](#visual-studio-code)
    + [Extensions](#extensions)
      - [Code Runner](#code-runner)
      - [Dracula Official](#dracula-official)
      - [ESLint](#eslint)
      - [HTML Boilerplate](#html-boilerplate)
      - [Hyper JavaScript](#hyper-javascript)
      - [IntelliSense for CSS class names in HTML](#intellisense-for-css-class-names-in-html)
      - [NPM](#npm-1)
      - [NPM Intellisense](#npm-intellisense)
      - [Open HTML in Default Browser](#open-html-in-default-browser)
      - [Prettier - Code formatter](#prettier---code-formatter)
    + [WorkSpaces](#workspaces)
    + [Themes](#themes)
  * [Other Code Editors](#other-code-editors)


# JavaScript
![JavaScript](https://github.com/robert-hoekstra/BlokTech/blob/master/backup/afbeeldingen/JavaScript.png)
For this course we used JavaScript. We started the Tech course with a bootcamp [Eloquent JavaScript](https://eloquentjavascript.net/). After two weeks we started with building an application. Why? because most of the stuff we encountered was going to be JavaScript-based.

## What is JavaScript
JavaScript is a script-language used by webdevelopers to to make webpages interactive. And to build webapplications. In most cases it is added on top of a HTML document (with added CSS).

JavaScript is a object-oriented language. It inherits trough prototyping and not through classes. Thus makes JavaScript different to other object-oriented languages.

JavaScript mainly runs on an engine within a browser (with exception of Node.JS).
The main browsers use the following engines:
* Chrome uses - V8
* Firefox - SpiderMonkey
* Internet Explorer - Chakra

In order to run JavaScript locally we need to use a package called Node.JS. We'll come to that later in the analyses
 
## Why do we use JavaScript
JavaScript is one of the most popular languages used by many people worldwide. Thus it is maintained and updated by the JavaScript community. Making it a state of the art recent language. The language is also supported by many browsers and thus devices.

The language is easily understandable and if written correctly it is easy to read by other developers.

## Threading
JavaScript is a single-thread language. That means that it can handle a one command at a time. However there are many methods to make JavaScript act like a multi-threading program.

## Client-Side
JavaScript can be used on the client side to enhance a webpage or add more functionalities. However not every client allows the use or supports JavaScript. JavaScript should be an addition instead of a requirement. 

## Server-Side
JavaScript can also be used for server-side-scripting. Thus the client does not need JavaScript as the server serves different files already worked on by JavaScript.

### Advantages
* Speed
* Simplicity
* Popularity
* Interoperability
* Server Load
* Rich interfaces
* Extended Functionality
* Versatility
* Updates

### Disadvantages
* Client-Side Security
* Browser Support

## Alternatives
* CoffeeScript
* Dart
* TypeScript
* ClojureScript
* Opal
* Elm
* Kaffeine
* Roy

## Sources:
[Pro's and Con's](https://guide.freecodecamp.org/javascript/advantages-and-disadvantages-of-javascript/)

# Node.JS
![NodeJS](https://github.com/robert-hoekstra/BlokTech/blob/master/backup/afbeeldingen/NodeJS.png)
For this project we used a package called Node.JS.

## What is Node.JS?
Node.JS is a package that comes with a JavaScript engine. Thus the package enables developers to write and run JavaScript locally without a browser environment. Node.JS can be installed on Windows, Mac OS X and Linux. 

## Why do we use Node.JS?
We use Node.JS to write a JavaScript application. But we can also use only other JavaScript based application. The main functionalities/packages that we use are NPM and Express. Both are discussed further on in this wiki.

With Node.JS we can run an application or server on a localhost with any desired port. Thus making development without an internet connection possible. But also without the need of a engine in a browser. 

## Engine
Node.JS comes with it's own engine required by JavaScript to run. It has a build in HTTP-server which enables a developer to run a webserver without environments as Apache en nginx.

## Install Node.JS
[Install Node.JS](https://nodejs.org/en/)
follow the instructions for your Operating System in order to install Node.JS on your machine.

[Node.JS Wiki](https://nl.wikipedia.org/wiki/Node.js)

# NPM
![Node-npm](https://github.com/robert-hoekstra/BlokTech/blob/master/backup/afbeeldingen/node-npm.png)
## What is NPM?
NPM is a package manager for JavaScript. It is the default manager within Node.JS.
Trough the terminal one can use the command-line client of NPM to get and install packages that are available within the NPM library. This makes it possible for developers to create applications with or on top of dependencies downloaded from NPM.
 
## Why do we use NPM?
With NPM it is easy for a developer to add dependencies to his or her application. The dependencies are maintained and fixed by the community. The packages are open-source and people can shoot in fixes so that the creator of the package can hotfix the dependency. Trough NPM it is easy to install dependencies that are required for an application, these dependencies are stated in the package.json file (discussed further on in this wiki).

## Installing NPM
NPM is automatically installed by installing Node.JS
One can then access the NPM functionalities by running the `'npm'` command in the terminal. I used my terminal on a Macintosh.

To check if NPM is correctly installed. Use `npm -v` in your terminal. If you get feedback stating the NPM version, it is correctly installed.

## Installing Packages (dependencies).JSON
To start using and installing packages one first need to create a package.json file in the root directory of the project. To do so, navigate with the terminal to the directory that is your root. Then execute the following command: `npm init`. Follow the instructions in your terminal. There should now be a newly created package.json in your directory. 

Now we can use the command: `npm install --save` followed by the `packagename` to install a package. The package can be found in the newly created node_modules folder.
Because we used the `--save` NPM automatically wrote the dependency to the package.json file.

Not all dependencies are needed for the end-user. Some are only functional for developer. thus we can use `npm install --savedev`. It will do the same thing as --save but now it will write to the dev dependencies section in your package.json file.

Now when we move our application (and package.json file) to another machine. One only has to run the `npm install` command to install all the required dependencies of the application. 

## Updating Dependencies
The sole purpose of installing packages this way and not just .zipping the whole project. Is that via NPM and the .json file, one can easily update all or some packages with the `NPM update` command.

## Alternatives
* Yarn
* Aptitude
* Bower
* Advanced Package Tool
* pnpm
* Linuxbrew
* ndm
* Nix Package Manager
* Pak
* Yum Package Manager
* jamjs
* Cloudsmith
* Alcatraz
* Verdaccio
* toast
* Open-Registry
* NeoSetup Updater
* RPM Package Manager
[More information about alternatives](https://alternativeto.net/software/npm/)

# Express.JS
![ExpressJS](https://github.com/robert-hoekstra/BlokTech/blob/master/backup/afbeeldingen/ExpressJS.jpeg)
## What is Express.JS
Express.JS is a web application framework for Node.jS. It makes it possible to develop web applications and use API's within the framework. It can serve static and dynamic files. it uses a templating engine to make developing web applications faster and more dynamic.

## Why do we use Express.JS
We use Express so that we have a application that can serve files static and dynamically. Express works great with NPM and MongoDB. Therefore it is a great framework to build a javascript application on.

## Installing Express
To install Express we can use the NPM commandline-client. By typing `npm install -g express` express.js will be installed globally on your machine.

To make Express available for your application. go to the root of the application and run the `npm install express --save` command. This will run the installation of the express package. Make sure that the entry point of your package.json is set to a file that is going to contain your application. For instance app.js

To start your application you have to set a few properties in your newly created app.js file:

_Code taken from Expressjs.com_
```
const express = require('express')
const app = express()
const port = 3000

app.get('/', (req, res) => res.send('Hello World!'))

app.listen(port, () => console.log(`Example app listening on port ${port}!`))
```

After that run the `node app.js` command to start your server on localhost:3000
This is the very foundation of your Express Framework

## Routing
Express makes it easy for us to implement routing to our application. Long story short, it enables to application to execute a command and thus producing a given output when it gets a request on a given path such as the root or /index /about /contact etcetera.

This makes it possible to handle and serve page-requests. But also to serve status codes to the user and handle error messages.

## Pro's and Con's of Express
**Pro**
* Quick setup
* Well Documented
* Support of middleware
* Support of packages
**Con**
* Hard to understand/learn
* Error messages are somewhat useless for beginners
* Security and functionality are not straightforward
* There is no go to or best way to set up your express installation. Which can get really frustrating.

## Add new functionalities
In express it is easy to add new functionalities by adding middleware and packages. This combination with Node, MongoDB and AngularJS is called the MEAN-Stack. And it is a pretty solid framework to start developing JavaScript driven applications.

## Alternatives
* Koa
* Strapi
* Hapi
* FeathersJS
* Sails.JS

[Express Website](https://expressjs.com)

# Templating
![EJS](https://github.com/robert-hoekstra/BlokTech/blob/master/backup/afbeeldingen/Ejs-logo.png)
## What is Templating
Templating is a method to develop fast and dynamic web applications. Templating makes it possible to write 'views' and 'partials' that can be combined together on multiple pages. This editting only one file will result in updating all the pages where the given partial is included.

## Views and Partials
When using EJS we work with Views and Partials in your application directory. Views are pages that include partials. We can make all kinds of partials such as a head, header and footer partial. 

## Including
We can then include those partials in a page within the views folder by using the `<%= footer.ejs %>` syntax.

Including makes it easy to dynamically build webpages and to update a single partial on multiple locations. By editting the partial itself.

## Why do we use Templating
We use templating to make a dynamic page. With Express we can serve static and dynamic files. however we want to serve content to the user when he calls for a unique URL such as a generated url for a user-profile. By using views and partials we van serve a server-side generated html page to the client.

Templating makes it fast and easy to write dynamic elements. 

## EJS
![EJS Logo](https://github.com/robert-hoekstra/BlokTech/blob/master/backup/afbeeldingen/Ejs-logo.png)
After several tries of different templating engines I used EJS. I think that EJS is a pretty solid templating engine and it is easy to understand and implement in a project.

## Start Using EJS
To start using EJS I highly recommend [This tutorial](https://scotch.io/tutorials/use-ejs-to-template-your-node-application)

It explains how to setup your application and how to combine express with EJS. 

If you want to use layouts one can install EJS Locals and EJS Express Layouts. However I have not used those applications.

### Pro's Con's
**Pro**
* Easy to understand
* The use of views and partials
* Including is easy!
* Documentation is great
* Lot's of online tutorials

**Con**
* Lack of Layout support.
* Different to PUG, therefore some tutorials can be quite hard to follow.
* The use of Views and Partials might be a bit confusing at first.

## Other Templating Engines
* PUG < uses a specific method of indenting to write and include HTML
* Handlebars < Easy syntax and use of layouts. Might be a better option than EJS in terms of writing better dynamic files.

# MongoDB
![MongoDB](https://github.com/robert-hoekstra/BlokTech/blob/master/backup/afbeeldingen/mongodb.jpeg)
## What is MongoDB
MongoDB is a database client that can run online or locally. It is used to create collections and store data in a dataset. By using a database an application can retrieve and write data to and from the database.

## Why do we use MongoDB
We use MongoDB to create users and store information / data that we need in order to make our dating application work.

## Install MongoDB
[Install Guide to MongoDB (OSX)](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-os-x/)

Follow the instructions from the MongoDB website to install MongoDB.

Make sure that your terminal supports a brew profile. To install brew, go to the following link [Install Brew](https://brew.sh/#install)

## How to use MongoDB
We can use Mongo by using the Mongo commandline-client. Start a new terminal and hit `mongod` to start the environment.

Type `use DATABASE_NAME` to create a new database and automaticaly switch to the given database.

You can check if you are in the right database by using `db`. To show all databases use `show dbs` 

Inside your newly created database you can create a collection. Collections are parts in your database where data is being stored. Such as: account, articles, products etc.

Use `db.createCollection(name, options)` to create a collection.

MongoDB can be quite a bummer and hard to work/communicate with. To make life easier we can use Mongo Compass. Get it here: [Install MongoDB Compass](https://www.mongodb.com/products/compass)

Compass gives us a Graphical User Interface in where we can see, create, delete and modify our databases and collections.

## Include MongoDB in Express
in order to let express communicate with MongoDB we have to follow a few requisites. 
I installed mongoose to my dependencies by using `npm install --save mongoose`
When mongoose is installed we edit our app.js with the following lines of code:

```
const mongoose = require('mongoose');
mongoose.connect('mongodb://localhost:27017/lcw1');
let db = mongoose.connection;

// Check for DB connection
db
.once('open', function(){
    console.log('Connected to MongoDB');
})
.on('error', function(){
    console.log(err);
});

```

This will setup mongoDB trough the Mongoose package. When running `Node app.js` (or `nodemon app.js`) We will get feedback in the terminal telling us that the connection to the database has been made.

## Pro's and Con's of MongoDB

**Pro**
* Quick setup of local database
* Synergy within the MEAN stack
* MongoDB Compass to check on MongoDB

**Con**
* Pretty abstract
* Files are hard to find/ hidden
* There is a bug in the latest version which can cause data loss on shutdown of your device.

## Alternatives
* PostgreSQL
* Redis
* MariaDB
* Microsoft SQL Server
* CouchDB
* ArangoDB
* CouchBase
* RethinkDB
* Oracle Database
* Firebird
* MySQL
* Cassandra
* Sedna
* Apache Cassandra
* RavenDB
* Amazon WorkDocs
* DynamoDB

# Linters
## What is a Linter
A linter is a piece of smallware that checks if code for a given language is written according the right syntax and markup (indenting, white space, lines etc) It helps the developer to write clean code so that it will be uniform between all users of the same linter.

## Why do we use Linters
We use linters to assist us in writing clean and neat code. A linter will tell us beforehand if something is wrong and that the code will most likely break or run. Linters are a must in my opinion. They help me write better code and understand the language syntax faster than I would without the linter. There are a lot of online linters in which you can parse your code in but you can also install a linter inside of your code editor, which I did. You can read more about it under the extensions section of Visual Studio Code in this wiki.

## Popular JavaScript Linters
### EsLint
* Support is up to date
* Easy Output
* Better checking of problems

### JsLint
* No Configuration
* No Custom Rules
* Errors can be really hard to understand

### JsHint
* Possibility to Configurate
* Can be very strict or very relaxed
* Library Support

### JSCS
* Aimed to proper writing of code instead of syntax.
* Not really a support of error handling.

## Popular CSS Linters

### CSSLint
* Plugable
* Custom Rules
* Aims at efficiency
* Discovers pattern problems
* Parse code in website at [csslint](csslinst.net)

### StyleLint
* Share configurations
* Autocorrect
* Understands latest CSS syntax
* 170 built-in rules
* Well tested

### CSSNano
* NPM Package
* Based on minifying css code (up tp 54% file reduction)
* Postproduction CSS file compiler

### Dirty Markup
* Online tool
* Can handle HTML and JavaScript as wel
* Configuration options

# Terminal (shell)
## What is the Terminal
The terminal is de command-line interface on an operating system. For this case I worked on a OSX operating system. This the terminal is running with a 'bash' profile by default. The terminal is an interface where one can execute specific commands wrote down on the command line.

## Why do we use the Terminal
We use the terminal for quite a lot during the project.
We can navigate, make directories, create empty files, install packages, execute and run programs. The terminal enables a user to execute specific commands that would otherwise be impossible to do trough the default osx functionalities.

## Bash
The terminal uses different kinds of profiles to run. For this project it is mandatory to have a bash profile. The bash profile enables us to work with the packages and applications such as node, express and NPM.
![My Star Wars Themed Terminal](https://github.com/robert-hoekstra/BlokTech/blob/master/afbeeldingen/terminalSW.png)

We can also customize our bash.profile. By customizing the bash profile we can change the behaviour of the terminal and the commandline. My commandline now tells me where I am and at what timestamp I executed a command. Also it asks me 'What would you like me to do 🎤.

I also added a allias that when I enter the `ls` command it actually executes `ls -GFh` which gives me a prettier overview of the directorylist.

I also added ANSI colors that makes it possible to have different colors in your terminal for hierarchy purposes.

I also customized apple's MOTD with `sudo nano /etc/motd`. So now when I start my terminal it displays a ASCII Star Wars titel.

I used the links below to customize my profile.

[A pretty neat website with a customization tutorial](https://natelandau.com/my-mac-osx-bash_profile/)
[Customize MOTD](http://osxdaily.com/2007/01/30/change-the-mac-os-x-terminals-message-of-the-day/)

## Theme
![Preferences of Apple's Terminal](https://github.com/robert-hoekstra/BlokTech/blob/master/afbeeldingen/Terminal-colors.png)
You can also change a lot of preferences trough the preference options. Such as themes and color usage. But also how the cursor reacts or add some shortcuts.

# GIT
![GIT](https://github.com/robert-hoekstra/BlokTech/blob/master/backup/afbeeldingen/git.png)
## What is GIT
Git is version management system. The system can read and contain complete file directories. Git works with repositories. Within the repositories one can make branches. 

Branches are basically copies of the masterbranch/repository. By making a branch you can work simultaneously on a piece of code without overwriting the master branch. When one is done developing in his branch. He can commit a pull request. Which eventually will merge with the master branch. Thus overwriting files and updating the Repository.

Repositories can be requested via several tools. Such as Github, GitHub Desktop, GitLab. But we can also use the terminal to contact with git! 

To do so one needs to install git on his machine first. The tutorial for installing GIT can be found here: [Install GIT Locally](https://gist.github.com/derhuerst/1b15ff4652a867391f03#file-mac-md)

## Why do we use GIT
We use GIT so we can work on a code project with multiple users. But we also have a form of version control of the application. We can commit, pull and comment on changes. And afterwards we can see all the changes being made and by whom.

Git is also very handy as a form of backup.
When one has comitted to a git (online) the git repo can be retrieved and cloned on an other machine.

## Forks
Within Git we can work with forks, called branches. Branches are a nice method that allows multiple users to work on the same piece of code without interfering with each other. When one is done with a fork it can request a pull request so that the fork/branch can be merged again with the master branch.

## Issues
A lot of packages and programs are available on GitHub as wel. This is great because everybody of the Git community can see and clone a repo and work on hotfixing. Because a lot of people for instance can use a package via de NPM manager. An application can quickly grow in the amount of users, thus a lot of bugs are most likely to be discovered. 

When somebody found such a bug it can shoot in an issue and give a proper description of the problem. How to reproduce the problem and how it possibly can be fixed.

## Commit
Committing is a form of compiling your directory so it is ready to be pushed into a branch. Committing is a form of snapshots of your project.

## Push
When you are done with all your commits you can also make a push. By pushing your commits you actually make changes to the branches/repo where the commits were allocated to. So before this stage, nothing changes to the live repo/branch. Until you make the actual push happen.

## GitHub
![Github Desktop](https://github.com/robert-hoekstra/BlokTech/blob/master/backup/afbeeldingen/githubdesktop.png)
## GitHub Desktop
GitHub Desktop is a GUI that makes all your connected repo's (locally) and branches available in a user interface. One can also commit and push (and pull) within the client if the repo's are connected to a url in github.

I used this GUI a lot during the course and I really liked working with it. However if it comes to merging and pulling out of different branches, for instance when we are working with several developers and multiple branches, I find the terminal a bit more handy than the GUI. 

NOTE: If you change branches in GitHub Desktop the previous branch becomes 'hidden' it might look like those files are deleted but that is not the case.

# Code Editors
## What is a Code Editor
A code editor is essentially a text editor that is optimized to work with code.
A code editor most likely changes behaviour based on the filetype you are working in.

Code editors contain different kinds of syntax profiles that can be selected so that we have some kind of 'grammar check' on the syntax of our code. Just like we are used from programs like Microsoft Office Word and Apple Pages.

Code editors make coding easier and most of the time they make working within a directory easier (it can see multiple documents connected with each other).

## Why do we use a Code Editor
We use a code editor for various reasons. Of course to write code in different languages. But also to be more productive while writing code. There are a lot of different editors (see the latest section of this chapter).

## Visual Studio Code
![Visual Studio Code](https://github.com/robert-hoekstra/BlokTech/blob/master/backup/afbeeldingen/VSC.png)
I used to write code in Sublime for quite a long time. During this year I switched to Brackets because of the live projection of your application in a browser which I found very handy.

However during this project I switched to Visual Studio Code. At first I did so because I wanted to run JavaScript within a local console (instead of needing a browser all the time). Later on when I fully understood JavaScript on a local machine. 

I started to love VSC even more. Some reasons why I like it:
* File management
* Extensions
* Linters
* Console
* Run Code
* Workspaces
* Themes
* Source control (GIT)commit via your code editor!

### Extensions
I installed quite some extensions that improve my workflow. You can easily browse and install extensions in the VSC extension section. The extensions that I installed are:

#### Code Runner
Code runner is an extension that gives the ability to run various pieces of code (multiple languages) within the code editor. The sole purpose why I downloaded VCS. I did not like the workflow of testing JavaScript in Chrome all the time.

#### Dracula Official
Dracula Official is in my opinion a great theme that changes color for the whole GUI but also for the syntax of all languages. It makes it easy read everything and the darker color scheme is pretty 

#### ESLint
The ESLint extension is an extension that checks my (JavaScript) code live while writing. It checks for definitions, syntax and code errors.

#### HTML Boilerplate
This extension is a beast. Just by typing HTML it will generate a complete boilerplate for HTML5 in which one can work.

#### Hyper JavaScript
Hyper JavaScript is great. Just like HTML Boilerplate we can just write something like `for` and it will generate a for loop in which we can adjust the variables later on.

#### IntelliSense for CSS class names in HTML
This extension is smart, it can read outside of a specific file you are working on. So if we want to add a css class to an html element it will search in all files and autocomplete while you are writing a classname.

#### NPM
This extension runs npm scripts defined in the package.json file. It validates installed modules against the dependencies defined in the package.json.

#### NPM Intellisense
Same goes for IntelliSense for CSS class names in HTML. This extension autocompletes stuff like `var express = require('AUTOCOMPLETE')` So it discovers packages within your workspace. Very useful to exclude typos! And it also gives a slight confirmation if the files that you are trying to require are actually reachable.

#### Open HTML in Default Browser
Right click, open to default browser. Nothing more nothing less.

#### Prettier - Code formatter
This should make stuff prettier. Except I did not yet get it to work properly.

### WorkSpaces
Workspaces are great. In VSC you can define a workspace and have a complete overview of all the files available in the directory. You get notified if a file has been changed (dots) and we can save changes from within VSC. Workspaces also enhance the functionality of the extensions written above.

### Themes
VSC comes with a lot default themes. And it also gives the option the install free and paid themes.
![Dracula Theme](https://github.com/robert-hoekstra/BlokTech/blob/master/backup/afbeeldingen/VSCGUI.png)

I choose for the Dracula Official Theme. I really like the purple/blue interface and the syntax coloring is really great easy to oversee. 

![Dracule active in my project](https://github.com/robert-hoekstra/BlokTech/blob/master/backup/afbeeldingen/Dracula-big.png)

## Other Code Editors
* Sublime <- In my opinion a lesser version of VSC. Same functionalities but less graphical and not really user-friendly if it comes to adding and modifying the editor. But it is really 'zen' so I think that working in Sublime has it's perks as wel.
* Brackets <- Live preview of your html. I used Brackets at the beginning of this year. Did not like it that much. 

* Atom <- As far as I have seen is Atom quite similar to VSC. Did not use Atom because VCS managed to fix all my problems.