To begin with you'll need to make sure the web starter generator is installed globally on your machine through `npm`. To do this you'll need to run:

    sudo npm install -g generator-web-starter

Or, to get the latest development version,

    sudo npm install -g forumone/generator-web-starter

After installing the generator you'll need to update your project by re-running the generator from inside the project directory with the following:

    yo web-starter:app

This will walk you through a series for prompts to help with configuration. If you originally setup the project with the generator it should already have the values you selected before pre-filled. If not then you'll need to compare the installed configuration through version control to determine which is correct and should be used.

Following completion of this you'll need to re-provision your vagrant machine:

    vagrant reload --provision

## Additional Documentation

- [Web Starter Wiki: Using the Project Generator](https://github.com/forumone/web-starter/wiki/Creating-a-project#using-the-project-generator)