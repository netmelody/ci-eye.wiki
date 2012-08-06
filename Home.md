![CI-Eye logo](https://raw.github.com/netmelody/ci-eye/master/doc/images/logo.png)_because it's not easy being green_
## About
CI-Eye is an infrastructure agnostic Continuous Integration build radiator requiring no installation and almost no set-up. How cool is that?

CI-Eye talks to many different CI servers through their public APIs (so no plug-ins required). Currently, support is offered for Hudson, Jenkins, and TeamCity, with plans for expansion to include other favourites.

CI-Eye runs as a standalone web application, so just spin up the jar and launch your favourite web browser. Done.

**CI-Eye is fun**, and that's really important for your radiator... There are pictures everywhere, which really gets your team going.

## Downloading
Grab the latest stable release here: <https://github.com/netmelody/ci-eye/downloads>

## Installation
None. No, *really*. Just run the Jar, that's all:

    java -jar ci-eye.jar 8888

That's it? You bet -- now just fire up a browser and hit `http://localhost:8888/` and you're away.

## Configuration
Just a little bit -- even I can stay awake.

* settings are stored in the `.ci-eye/` directory, found in your home directory
* `views.txt` defines the views that are presented on the radiator
* `pictures.txt` defines pictures displayed for committers, with the `pictures/` sub-directory storing the images themselves (or you can use Gravatar if you like)
* `logging.properties` defines the logging settings, with log files usually stored in the `logs/` sub-directory

For the keen amongst us, there is some [[in-depth documentation of configuration|Configuration]].

## Screenshots
![Demo Mode](https://raw.github.com/netmelody/ci-eye/master/doc/screenshots/demo.png)

## Building From Source
If you want to obtain (and build) the latest source code, perform the following:

    git clone git://github.com/netmelody/ci-eye.git
    ant jar

## Acknowledgements
Thanks to [@codebetterCI](http://twitter.com/#!/codebetterCI) for hosting a TeamCity CI project for CI-Eye itself -- see [http://teamcity.codebetter.com/](http://teamcity.codebetter.com/project.html?projectId=project139&guest=1)

Thanks to [TIM Group](http://www.timgroup.com), my employer, for their help and support -- and for being live guinea-pigs for CI-Eye.

## License
Copyright &copy; 2011-, [Tom Denley](https://github.com/scarytom). Licensed under [Apache 2 License](https://raw.github.com/netmelody/ci-eye/master/LICENSE).