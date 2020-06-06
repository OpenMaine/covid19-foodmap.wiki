This page provides an overview of the tech stack, patterns, and coding coventions used by the Maine Food Map

## Tech Stack
* JQuery 3 is used to manage HTML DOM interactions (https://blog.jquery.com/)
* Bootstrap 4 is the primary UI library (https://getbootstrap.com/docs/4.0/getting-started/introduction/). Additional UI libraries should not be used unless equivalent functionality does not exist within Bootstrap.
* HandlebarsJS is used for HTML templating (https://handlebarsjs.com/). All extensions methods for Handlebars must be placed in extensions/handlebarsHelpers
* Select2 is used to add autocompletion and improved styling to selection inputs (https://select2.org/).
* Asynchronous network operations should use JQuery's Deferred API (https://api.jquery.com/jQuery.Deferred/). Conceptually this API is rooted in the pattern of Promises https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Asynchronous/Promises

## JavaScript Coding Conventions
* Variable and file names are camelCased
* Class names are PascalCased
* Only one class should be declared per file
* Use descriptive variable names. An array containing food pantry data would be better named 'foodPantryData' than 'data'. Don't worry about long names - capturing the intent of a variable is the focus.
* Always use the ES6 syntax for class declarations. For an overview please see https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes. 
* Class methods and variables that begin with an underscore (i.e. _setLegend, _dataService) are private and should only be used within their declaring class. All other methods and variables are public.

## CSS Style Guidelines
* Do not use inline styles. All styles must be in a dedicated stylesheet.
* Each HTML page should have its own stylesheet. The shared stylesheet is only used for styles actively used by multiple HTML pages. 
* CSS values that are applied to multiple selectors should be defined by custom properties (https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties). Custom properties are defined in the :root pseudo-element of the stylesheet.
* Classes and identifiers should use lowercase alphanumeric characters. Multi-word names are hyphen-separated.

## Architectural Patterns
Under construction...