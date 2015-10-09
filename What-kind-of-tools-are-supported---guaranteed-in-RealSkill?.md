* [Bower](https://github.com/Real-Skill/support/wiki/What-kind-of-tools-are-supported---guaranteed-in-RealSkill%3F#bower)
  * [Good practices](https://github.com/Real-Skill/support/wiki/What-kind-of-tools-are-supported---guaranteed-in-RealSkill%3F#good-practices-1)
  * [Example bower.json](https://github.com/Real-Skill/support/wiki/What-kind-of-tools-are-supported---guaranteed-in-RealSkill%3F#example-bowerjson)
* [NPM](https://github.com/Real-Skill/support/wiki/What-kind-of-tools-are-supported---guaranteed-in-RealSkill%3F#npm)
  * [Good practices](https://github.com/Real-Skill/support/wiki/What-kind-of-tools-are-supported---guaranteed-in-RealSkill%3F#good-practices)
  * [Example package.json](https://github.com/Real-Skill/support/wiki/What-kind-of-tools-are-supported---guaranteed-in-RealSkill%3F#example-packagejson)
  * [Required configuration](https://github.com/Real-Skill/support/wiki/What-kind-of-tools-are-supported---guaranteed-in-RealSkill%3F#required-configuration)
* [JSHint](https://github.com/Real-Skill/support/wiki/What-kind-of-tools-are-supported---guaranteed-in-RealSkill%3F#jshint)
  * [Example .jshintrc](https://github.com/Real-Skill/support/wiki/What-kind-of-tools-are-supported---guaranteed-in-RealSkill%3F#example-jshintrc)
  * [Example .jshintignore](https://github.com/Real-Skill/support/wiki/What-kind-of-tools-are-supported---guaranteed-in-RealSkill%3F#example-jshintignore)
  * [Required configuration](https://github.com/Real-Skill/support/wiki/What-kind-of-tools-are-supported---guaranteed-in-RealSkill%3F#required-configuration-1)
* [GruntJS](https://github.com/Real-Skill/support/wiki/What-kind-of-tools-are-supported---guaranteed-in-RealSkill%3F#gruntjs)

# Bower
Create your own **bower.json** file that contains all of the front-end dependencies for your project.

##Good practices:

* add the `name` of your application/package and make sure that is meaningful
* add a `version` number for your application/package 
* use `private` property with `true` value to set the package remain private
* use fixed versions of your dependencies (without `~` and `^`) to prevent unexpected problems in your application when package change
* don't put any information about source of the repository - if you keep your answers there it will be harder to find them

##Example bower.json 

```
{
  "name": "angularjs-scaffolding",
  "version": "0.0.0",
  "private": true,
  "dependencies": {
    "angular": "1.3.15",
    "bootstrap": "3.1.1"
  },
  "devDependencies": {
    "angular-mocks": "1.3.15"
  }
}
```

Once you have created your `bower.json` file you can install locally all of the dependencies:

```
bower install
```

# NPM

Create your own **package.json** to manage the dependencies for your project.

##Good practices:

* add the `name` of your application/package and make sure that is meaningful
* add a `version` number for your application/package 
* use `private` property with `true` value to set the package remain private
* use fixed versions of your dependencies (without `~` and `^`) to prevent unexpected problems in your application when package change
* don't put any information about source of the repository - if you keep answers there it will be harder to find them

##Example package.json 
```
{
  "name": "angularjs-e2e-scaffolding",
  "version": "0.0.0",
  "private": true,
  "dependencies": {},
  "devDependencies": {
    "grunt": "0.4.5",
    "grunt-cli": "0.1.13",
    "grunt-contrib-connect": "0.7.1",
    "grunt-contrib-jshint": "0.11.2",
    "grunt-contrib-watch": "0.6.1",
    "grunt-protractor-runner": "1.1.4",
    "grunt-protractor-webdriver": "0.1.9",
    "protractor": "2.1.0",
    "jasmine": "2.3.2",
    "jasmine-reporters": "2.0.7",
    "jasmine-spec-reporter": "2.4.0",
    "load-grunt-tasks": "0.4.0"
  },
  "scripts": {
    "postinstall": "webdriver-manager update --standalone",
    "test": "grunt verify --force"
  }
}

```

Once you have created your `package.json` file you can install locally all of the dependencies:

```
npm install
```
 
##Required configuration
You are required to specify `test` property inside scripts object in your `package.json` file responsible for running all tests for your project. Furthermore, make sure that the tests reports are placed into `target/report-name.xml` file.

```
npm test
```

More information about specific test configuration:
* [Unit tests]()
* [E2E tests]()

# JSHint
JSHint is a static code analysis tool used in software development for checking if JavaScript source code complies with coding rules. It was designed to be very configurable.

Adding to your project `.jshintrc` file you can specify which JSHint options turn on or off. To skip files from JSHint just list them in `.jshintignore` file.

##Example .jshintrc

```
{
  "bitwise": true,
  "browser": true,
  "camelcase": true,
  "globals": {
    "angular": true
  }
}
```

##Example .jshintignore

```
app/bower_components/**
node_modules/**
target/**
```

##Required configuration
Make sure that the results of validation are put into `target/jshint.xml` file. Example configuration: [grunt jshint:default]()  

# GruntJS

Grunt is the JavaScript task runner. It is highly recommended to use it to run, verify and test locally RealSkill projects.

## Recommended basic Gruntfile.js tasks

### grunt serve

#### Plugins 
* [grunt-contrib-watch](https://github.com/gruntjs/grunt-contrib-watch) - to run predefined tasks whenever watched file patterns are added, changed or deleted
* [grunt-contrib-connect](https://github.com/gruntjs/grunt-contrib-connect) - to start a connect web server

Enable plugins inside your Gruntfile by adding:
```
grunt.loadNpmTasks('grunt-contrib-watch');
grunt.loadNpmTasks('grunt-contrib-connect');

```

Poniżej jest pokazana podstawowa konfiguracja serwera 

```
watch: {
    livereload: {
        options: {
            livereload: '<%= connect.options.livereload %>'
        },
        files: ['app/**/*.html', 'app/**/*.js']
    }
},
 connect: {
    options: {
        port: 9000,
                livereload: 35729,
                hostname: '127.0.0.1'
    },
    livereload: {
        options: {
            open: true,
                    middleware: function (connect)
            {
                return [connect().use('/bower_components',
                        connect.static('./bower_components')),
                        connect.static(config.app)
                ];
            }
        }
    }
}
```
'
```
grunt.registerTask('serve', ['connect:livereload', 'watch']);
```

To start application in live reload mode:

```
grunt serve
```  

### grunt jshint

#### Plugins
* [grunt-contrib-jshint](https://github.com/gruntjs/grunt-contrib-jshint) - to validate files with JSHint


```
jshint: {
    default: {
        options: {
            jshintrc: true
        },
        files: {
            src: ['app/**/*.js', 'test/**/*.js', '!app/bower_components/**/*.js']
        }
    },
    verify: {
        options: {
            jshintrc: true,
            reporter: 'checkstyle',
            reporterOutput: 'target/jshint.xml'
        },
        files: {src: ['app/**/*.js', 'test/**/*.js', '!app/bower_components/**/*.js']}
    }
}

```

To run verify jshint:

```
grunt jshint:default
```  

```
grunt jshint:verify
```  

### grunt test:dev

To unit tests in development mode:

```
grunt test:dev
```  

### grunt test:e2e

To run e2e tests in development mode:

```
grunt test:e2e
```  

# Karma
**karma.conf.js**   
Report: `target/test-results.xml`

# Jasmine

# Protractor
**protractor.conf.js**     
Report: `target/protractor-results.xml`