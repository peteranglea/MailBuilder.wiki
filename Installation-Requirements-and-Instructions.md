# Requirements
* PHP 5.2 or above
* MySQL
* [Sass/Scss](http://sass-lang.com) (optional)
* [Node.js](http://nodejs.org) (npm)

Once you have npm installed, if you have not already done so, you will want to install the `grunt-cli` package globally.
```
$ npm install -g grunt-cli
```
You'll be using grunt to precompile and concatenate any new templates and associated scripts you add to MailBuilder apart from the default themes provided.

# Installation/Setup
## Get Dependencies
Begin by cloning the MailBuilder repo and running
```
$ npm install
```

## Set Up Database
Next, you'll need to setup the MySQL database, tables, and user
[instructions forthcoming]
Create a few records in the `folders` table (for now, until a GUI is made for that)

## Config file
Make a copy of the `config.sample.php` file and save it as `config.php`. Change the variables at the top to match your database configuration and other environment variables. When you fetch updates from this repo in future, check the new `config.sample.php` for any additions/changes to your config file.