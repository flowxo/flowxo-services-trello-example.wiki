The Grunt Runner is a really simple way of running your methods.

The [gruntfile.js](https://github.com/flowxo/flowxo-services-trello-example/blob/2c43b37b9d56d03f7226db47103a0db7ad5c55b7/Gruntfile.js) has a number of useful tasks that you can run from your command line.

Make sure your current working directory is at the location of the gruntfile.js.

Any grunt task can be run from the command line by typing ```grunt [taskname]```.  Here are the tasks that you can use:

1. ```grunt``` - this will run the default grunt task which is to beautify your code and lint it.
2. ```grunt init``` - this installs the Flow XO SDK dependencies
3. ```grunt auth``` - this launches a browser window so that you can authenticate with your external API. Your credentials will then be written to credentials.json, so that the next task will work.
4. ```grunt run```  - this allows you to choose a method to test. It will use your credentials.json to run your methods against your service's real API.
5. ```grunt run --record``` - used to run a sequence of methods and write to a ```runs.json``` file for replay.
6. ```grunt run --replay``` - used to replay a sequence of methods from the ````runs.json``` file.

You can find more details about using ```grunt run --record``` and ```grunt run --replay``` to record integration tests in the [documentation](https://github.com/flowxo/flowxo-sdk#recording-integration-tests).