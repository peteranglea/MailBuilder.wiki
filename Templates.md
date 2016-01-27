**Before you begin, [download this sample template](https://github.com/peteranglea/mailbuilder-cerberus-fluid) to see an example of all this in action.**

By using the [handlebars.js](http://handlebarsjs.com) library and some simple JSON, anyone can create their own MailBuilder templates with ease. If you are not familiar with the handlebars framework, take some time first to read their docs.

# 1. Creating a MailBuilder template
Each template is stored in its own folder in the MailBuilder template directory (`/templates` unless you changed it in the `config.php` file). Each template should be in its own directory and they should all be placed directly under the main `/templates` directory. They should not be nested under other templates. A template named "newtemplate" would go here:
```
/templates
  /newtemplate 
```

## 1.a. Handlebars files
There are three types of files (some optional) that comprise a MailBuilder template: handlebars, json, and markdown

### 1.a.i. Component files - `[filename].handlebars`
The majority of the files in your template folder will be `[name].handlebars` files. We'll refer to these as **components**. Create a component for each individual piece of your template. These are components that users can drag and drop, use and reuse in any order inside your template. They should be coded as self-contained chunks of HTML as much as possible. This means that the component can be used freely (just about) anywhere within the template and doesn't rely on code from surrounding components to render properly.

The `.handlebars` component files are just normal HTML with ``{{...}}`` tags where user-supplied content should go. Some components may not even have content areas. An image component might look like this:
```html
<img src="{{src}}" alt="{{alt}}" />
```

Handlebars also lets you use ``{{#if foo}}...{{/if}}`` tags for conditional content. So if you want to allow your image component to be clickable with a link:
```html
{{#if url}}<a href="{{url}}">{{/if}}
<img src="{{src}}" alt="{{alt}}" />
{{#if url}}</a>{{/if}}
```

### 1.a.ii. Helpers file (optional) - `helpers.js`
If you'd like to write a custom javascript function to parse your component's output before adding it to the template, you can utilize [handlebars "helpers"](http://handlebarsjs.com/#helpers). Since all your template components and scripts will be concatenated with the other MailBuilder templates in your app, **you must namespace your helpers** to avoid the possibility of affecting other templates' components.

This example helper function filters line breaks out of a paragraph component and converts them to `<br>`s and also weeds out any `<script>` tags:
```html
<!-- paragraph.handlebars -->
<p>{{{newtemplate-paragraph text}}}</p>
```
```javascript
// helpers.js
Handlebars.registerHelper('newtemplate-paragraph', function(data) {
  var returnValue = data.replace(/\n/g, '<br />');
  var returnValue = returnValue.replace(/<(\/?)(script)(\s*\/?)>/gi, '&lt;$1$2$3&gt;');
  return returnValue;
});
```
**Put all template helper functions together in a `helpers.js` file.** When Grunt builds your template scripts, it will look for them at that URL.

## 1.b. Required JSON files
### 1.b.i. default.json
### 1.b.ii. info.json

## 1.c. Help file (optional)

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