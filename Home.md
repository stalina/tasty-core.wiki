# Tasty-core wiki for developers 

## Gulp usage
2 goals are difined in the gulpFile.js : 

1. test : which will launch the unit tests using **jasmine**. Test files are in the folder `/spec/unit`
1. it : which will launch the unit tests using **jasmine** and **phantomjs** as headless browser. Test files are in the folder `/spec/it`

### Coverage
Coverage is managed by [istanbul](http://gotwarlost.github.io/istanbul/) and integrated with [gulp-istanbul](https://github.com/SBoudrias/gulp-istanbul).

Before testing, the hooks are installed. Tests are run Then reports are générated.

To check how this is orchestrated, check `gulpfile.js` on the `pre-test` and `test` steps.
