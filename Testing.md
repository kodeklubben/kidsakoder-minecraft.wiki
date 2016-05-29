# pytest
For simple unit testing we use Pytest. 
To run the test suite, simply run the following while in the project directory in the `master` machine:
```
py.test
```

The unit tests are located in the **[/tests/](../blob/master/tests/)** directory of the project. 
Pytest automatically detects any file starting with `test_`. Any method in these files starting with `test_` will be detected.

For more info about unit testing using Pytest in Flask visit the [Pytest docs](https://pytest.org/latest/contents.html) and [Flask-Testing](http://flask.pocoo.org/docs/0.10/testing).

# Travis CI
We also use [Travis CI](https://travis-ci.com/) to automate the test process. 
Any time you push changes to GitHub, the test suite is executed automatically, decreasing the likelihood of a broken build.

Settings for Travis are located in the **[.travis.yml](../blob/master/.travis.yml)** file.