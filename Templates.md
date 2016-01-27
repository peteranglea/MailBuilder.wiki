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
Apart from the handlebars components and helper file, there are two important JSON files each MailBuilder template **must** have in order to work.
### 1.b.i. `info.json`
The `info.json` file describes the template and the individual components within it. It may be helpful to look at a sample info.json file to get the gist (GitHub pun), but here's the format:
```json
{
  "name": "My Amazing Template",
  "components": {
    "header": {
      "name": "Header"
    },
    "button": {
      "name": "Button",
      "fields": {
        "text": {
          "value": "Click me!",
          "type": "text",
          "label": "Button text"
      	},
        "link": {
          "value": "http://www.google.com",
          "type": "text",
          "label": "URL"
      	},
        "color": {
          "value": "#222222",
          "type": "text",
          "label": "Button color"
        }
      }
    },
    "paragraph": {
      "name": "Text Paragraph",
      "fields": {
        "text": {
          "value": "Lorem ipsum...",
          "type": "textarea",
          "label": "Text"
        }
      }
    }
  }
}
```
Begin with the `name` attribute which is the human-readable name for your template that users will see when they choose a template for their email.

The rest of the file is for describing the `components` in your template. In this sample, there are three listed (although most templates will have _many_ more): `header`, `button`, and `paragraph`. The key for each component object should be the filename of that component without the extension (`.handlebars`). Thus, `header` in this example points to the component at `header.handlebars`, `button` refers to `button.handlebars`, and so on.

Every component needs a human-readable `name` (this will show in the draggable component list and the Components tab on the edit screen).

Some components will have user-fillable `fields` (the `{{...}}` handlebars tags), some will not. In this example, `header.handlebars` has no fields, therefore all it needs is a name. `button.handlebars` and `paragraph.handlebars`, however, do have fields so we must list and define them here.

The key for each field (ie. `text`, `link`, `color`) relates to the component tag by that name (ie. `{{text}}`, `{{link}}`, `{{color}}`).

Each field must have `value`, `type`, and `label` value pairs.
* `value` can be left blank unless you want it to be pre-filled.
* `type` options are either `text` or `textarea` (for now; in the future it might include `checkbox`, `select`, or `color`, etc.)
* `label` is the human-readable label for that field.

If a component has more than one field (like `button.handlebars` in the example above), the field you list first in this file will be what shows in the "peek," the textual preview next to the component name on the edit screen. This is really helpful for finding the component you need to edit in the (potentially) long list of components on the edit screen. We've chosen here to list the `button`'s `text` field first to distinguish it from other buttons in the email that might be labeled differently (ie. "Register", "More info", "Sign up").

### 1.b.ii. `default.json`
This second required JSON file is a template for the default layout of this template. When a user starts a new email, this is what they will begin with. Starting with a default template rather than starting from scratch every time will make reduce the possibility of error (assuming your template components are intended to go in a certain, loosely-defined order) and speed up email creation.

The file is essentially a `components` object with an array of components and their associated values which you want to have pre-populated. Again, working from a sample default.json file would be helpful here.
```json
{
  "components": [
    {
      "name": "header"
    },
    {
      "name": "logo",
      "data": {
        "url": "",
        "alt": "Logo",
        "src": "http://placehold.it/200x50"
      }
    },
    {...},
    {
      "name": "footer"
    }
  ]
}
```
The `name` of each component listed should correspond to one of the components listed in the `info.json` file.

For components with fields, you can list any data you want pre-populated with the `data` object.

This example above creates a default layout that starts with a block of header code, adds a logo and some other components, and finishes with the footer.

## 1.c. Help file (optional)
The last file you can include with your template is a `help.md` file. If you include this file, a "Help" tab will show on the edit screen.

Use this file to give user-friendly directions on how to use your template, some sample content/code users can copy/paste, or contact information for technical support. 

This is a user-facing file. If you want somewhere to document technical details for developers, we recommend simply putting that in a `README.md` file.

## 1.d. Miscellaneous
You may want the ability to write custom HTML blocks in your templates. If so, include a `code` component in your template. If this exists, all components will include a "Convert to HTML" button.

```html
<!-- code.handlebars -->
<!-- Note: using triple-stash to avoid HTML escaping -->
{{{code}}}
```
```json
// info.json
/*...*/
"code": {
  "name": "Custom HTML",
  "fields": {
    "code": {
      "value": "",
      "type": "textarea",
      "label": "HTML"
    }
  }
}
/*...*/
```

## 1.e. Testing templates
Every time you make a change to any of your template files (`.handlebars`, `.json`, `.js`), run `grunt` to assemble everything.
```bash
$ grunt
```
This will (re-)precompile your handlebars templates and concatenate all your templates scripts into the `/js/build/` directory.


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