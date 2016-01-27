**Complete template building instructions forthcoming. In the meantime, [download this sample template](https://github.com/peteranglea/mailbuilder-cerberus-fluid) to see how it works.**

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
To use a template with MailBuilder, start by simply placing all the template files provided in a their own directory under the `/templates` directory. Each template should be in its own directory and they should all be placed directly under the main `/templates` directory. They should not be nested under other templates. The directory structure should look like this.
```
/templates
  /some-template
  /another-template
  /templatesfordayz
```
If the template is on GitHub, you can do this easily by cloning the template's repo inside the `/templates` directory.
```bash
$ cd templates
$ git clone https://github.com/[some-repo].git
```
The last step is to run:
```bash
$ grunt
```
This will precompile all your `.handlebars` files and concatenate all other `.js` and `.json` files into the `/js/build` directory.