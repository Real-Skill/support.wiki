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
  * [Recommended basic Gruntfile.js tasks](https://github.com/Real-Skill/support/wiki/What-kind-of-tools-are-supported---guaranteed-in-RealSkill%3F/#recommended-basic-gruntfilejs-tasks)
      * [grunt serve](https://github.com/Real-Skill/support/wiki/What-kind-of-tools-are-supported---guaranteed-in-RealSkill%3F/#grunt-serve)
      * [grunt jshint](https://github.com/Real-Skill/support/wiki/What-kind-of-tools-are-supported---guaranteed-in-RealSkill%3F/#grunt-jshint)
      * [grunt test:dev](https://github.com/Real-Skill/support/wiki/What-kind-of-tools-are-supported---guaranteed-in-RealSkill%3F#grunt-testdev)
      * [grunt test:e2e](https://github.com/Real-Skill/support/wiki/What-kind-of-tools-are-supported---guaranteed-in-RealSkill%3F#grunt-teste2e)
      * [grunt verify --force](https://github.com/Real-Skill/support/wiki/What-kind-of-tools-are-supported---guaranteed-in-RealSkill%3F#grunt-teste2e)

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
  "name": "angularjs-scaffolding",
  "version": "0.0.0",
  "private": true,
  "dependencies": {},
  "devDependencies": {
    "grunt": "0.4.5",
    "grunt-cli": "0.1.13",
    "grunt-contrib-connect": "0.7.1",
    "grunt-contrib-jshint": "0.11.3",
    "grunt-contrib-watch": "0.6.1",
    "grunt-karma": "0.10.1",
    "grunt-protractor-runner": "1.1.4",
    "grunt-protractor-webdriver": "0.1.9",
    "protractor": "2.1.0",
    "jasmine": "2.3.2",
    "jasmine-reporters": "2.0.7",
    "jasmine-spec-reporter": "2.4.0",
    "karma": "0.12.16",
    "karma-coverage": "0.3.1",
    "karma-jasmine": "0.1.5",
    "karma-junit-reporter": "0.2.2",
    "karma-phantomjs-launcher": "0.1.4",
    "karma-spec-reporter": "0.0.13",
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
Make sure that the results of validation are put into `target/jshint.xml` file. Example configuration: [grunt jshint](https://github.com/Real-Skill/support/wiki/What-kind-of-tools-are-supported---guaranteed-in-RealSkill%3F/#grunt-jshint)  

# GruntJS

Grunt is the JavaScript task runner. It is highly recommended to use it to run, verify and test locally RealSkill projects.

## Recommended basic Gruntfile.js tasks

### grunt serve

#### Plugins
* [grunt-contrib-watch](https://github.com/gruntjs/grunt-contrib-watch) - to run predefined tasks whenever watched file patterns are added, changed or deleted
* [grunt-contrib-connect](https://github.com/gruntjs/grunt-contrib-connect) - to start a connect web server

Enable `grunt-contrib-watch` and `grunt-contrib-connect` and plugins inside your Gruntfile by adding:
```
grunt.loadNpmTasks('grunt-contrib-watch');
grunt.loadNpmTasks('grunt-contrib-connect');
```

#### Exemplary `watch` and `connect` tasks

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

Register `serve` as an alias task for `connect:livereload` and `watch` 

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

Enable `grunt-contrib-jshint` plugin inside your Gruntfile by adding:

```
grunt.loadNpmTasks('grunt-contrib-jshint');
```

#### Exemplary `jshint` task
```
jshint: {
    default: {
        options: {
            jshintrc: true
        },
        files: {
            src: ['app/**/*.js', 
                  'test/**/*.js',  
                  '!app/bower_components/**/*.js']}
    },
    verify: {
        options: {
            jshintrc: true,
            reporter: 'checkstyle',
            reporterOutput: 'target/jshint.xml'
        },
        files: {src: ['app/**/*.js', 
                      'test/**/*.js', 
                      '!app/bower_components/**/*.js']}
    }
}
```

To run verify jshint:

```
grunt jshint:default
```  

To verify jshint and create **.xml report**:

```
grunt jshint:verify
```  

### grunt test:dev

#### Plugins

* [grunt-karma](https://github.com/karma-runner/grunt-karma) - Grunt plugin for Karma

Enable `grunt-karma` plugin inside your Gruntfile by adding:

```
grunt.loadNpmTasks('grunt-karma');
```

#### Exemplary `karma` task

```
karma: {
    options: {
        configFile: 'test/karma.conf.js'
    },
    unit: {
        singleRun: true
    },
    dev: {
        singleRun: false
    }
}
```

* `karma:dev` keep the karma server up after a test run
* `karma:unit` run tests and then exit with an exit code of 0 or 1 depending on whether all tests passed or any tests failed.

Register `test:dev` as an alias task for `karma:dev` 

```
grunt.registerTask('test:dev', ['karma:dev']);
```

To run unit tests in development mode:

```
grunt test:dev
```  


### grunt test:e2e
#### Plugins

* [protractor](https://github.com/angular/protractor) - runs tests against your application running in a real browser, interacting with it as a user would
* [grunt-protractor-runner](https://github.com/teerapap/grunt-protractor-runner) - for running Protractor runner
* [grunt-protractor-webdriver]() - for starting Protractor's bundled Selenium WebDriver

Enable `grunt-protractor-webdriver` plugin inside your Gruntfile by adding:

```
grunt.loadNpmTasks('grunt-protractor-webdriver');
```

#### Exemplary `connect:test`, `protractor-webdriver` and `protractor` tasks

```
connect: {
    test: {
        options: {
            base: ['app'],
            port: 9001
        }
    }
},
protractor_webdriver: {
    driver: {
        options: {
            path: 'node_modules/.bin/',
            command: 'webdriver-manager start',
            keepAlive: true
        }
    }
},
protractor: {
    options: {
        configFile: 'test/protractor.conf.js',
        keepAlive: false,
        noColor: false
    },
    chrome: {
        options: {
            args: {
                browser: 'chrome'
            }
        }
    },
    firefox: {
        options: {
            args: {
                browser: 'firefox'
            }
        }
    },
    phantomjs: {
        options: {
            args: {
                browser: 'phantomjs'
            }
        }
    }
}
```

Register `test:e2e` as an alias task for `connect:test`, `protractor_webdriver` and `protractor:chrome` 

```
grunt.registerTask('test:e2e', ['connect:test', 'protractor_webdriver', 'protractor:chrome']);
```

To run e2e tests in development mode:

```
grunt test:e2e
```  

### grunt verify --force

```
 grunt.registerTask('verify', ['jshint:verify', 
                               'karma:unit',
                               'connect:test',
                               'protractor_webdriver', 
                               'protractor:chrome']);
```

# Karma
**karma.conf.js**   
Report: `target/test-results.xml`

# Jasmine

# Protractor
**protractor.conf.js**     
Report: `target/protractor-results.xml`