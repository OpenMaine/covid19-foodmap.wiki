# Welcome to the covid19-foodmap wiki!

To get involved with this project, join our [#p-covid19](https://openmaine.slack.com/archives/CVAJG3S8M) Slack channel. Need an invite to the Open Maine Slack? You can join [here](https://join.slack.com/t/openmaine/shared_invite/zt-57d28mv4-j~WPnaNxVq43GDX~3Te4Hg). 

## What is the Food Map Project? 
### What Problem does it Solve?
In a nutshell the goal is to provide an easy and accurate tool for people in need to lookup where they can get food in this time of need. Some of the primary resources available now aren’t the easiest to navigate and don’t always have key information that would help plan a trip such as hours of operation. 

The Food Map Project began as a response to the needs of a the local mutual aid group MainersTogether. Organizers speak daily with people who need assistance accessing food support and hunger relief services. The existing maps and locations for food pantries and pickups were not up to date; we are working with them to create an easily searchable map that organizers and the public can access. We are now collaborating with both MainersTogether and the Good Shepherd Food Bank on data collection and maintenance.

### What Technologies, Techniques & Frameworks Does It Use?
* JQuery 3 is used to manage HTML DOM interactions (https://blog.jquery.com/)
* Bootstrap 4 is the primary UI library (https://getbootstrap.com/docs/4.0/getting-started/introduction/). Additional UI libraries should not be used unless equivalent functionality does not exist within Bootstrap.
* HandlebarsJS is used for HTML templating (https://handlebarsjs.com/). All extensions methods for Handlebars must be placed in extensions/handlebarsHelpers
* Select2 is used to add autocompletion and improved styling to selection inputs (https://select2.org/).
* Asynchronous network operations should use JQuery's Deferred API (https://api.jquery.com/jQuery.Deferred/). Conceptually this API is rooted in the pattern of Promises https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Asynchronous/Promises

### I Want to Contribute!
New here? Join our Slack channel on Open Maine Slack (see above for joining info) and come introduce yourself. We welcome new ideas for enhancements and always need help with documentation!

### Who Can I ask for help?
* Project Manager: Jenna Shue > jenna.k.shue@gmail.com
* Development Questions: Jon Janelle > jonjanelle1@gmail.com