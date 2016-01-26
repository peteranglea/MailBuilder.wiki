By using the [handlebars.js](http://handlebarsjs.com) library and some simple JSON, anyone can create their own MailBuilder templates with ease.

# 1. Creating a MailBuilder template
Each template is stored in its own folder in the MailBuilder template directory (`/templates` unless you changed it in the `config.php` file).

## 1.a. Handlebars files
### 1.a.i Component files
### 1.a.ii Helpers file (optional)

## 1.b Required JSON files
### 1.b.i default.json
### 1.b.ii info.json

## 1.c Help file (optional)

# 2. Downloading templates

# 3. Compiling templates with Grunt
Before you can use any new templates with MailBuilder, `cd` to the project directory and run:
```
$ grunt
```
This will precompile all your `.handlebars` files and concatenate all other `.js` and `.json` files into the `/js/build` directory.