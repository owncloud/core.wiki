There are integration tests using behat and selenium in /tests/ui

Download Selenium standalone server jar from http://docs.seleniumhq.org/download/

These tests were made to run using chrome webdriver at the moment of writing this wiki page.

So you should have installed chrome browser and chromedriver. Download chrome from usual origins.

Download the chromedriver from: https://sites.google.com/a/chromium.org/chromedriver/ and place it in the same folder as the selenium server.

To start selenium server do:
```
java -jar selenium-server-standalone-3.0.1.jar -port 4445
```
Change 3.0.1 for the version of your downloaded selenium server version.

Prepare a server installation, you could use some scripts from my integration tests environment https://github.com/SergioBertolinSG/behat_owncloud_env or use your own way to install it.

Before running the tests you have to set three environment variables:

SRV_HOST_NAME, SRV_HOST_URL and SRV_HOST_PORT e.g.:

```
export SRV_HOST_NAME=localhost
export SRV_HOST_URL=owncloud-core
export SRV_HOST_PORT=80
```

being the SRV_HOST_URL the path added to host to access the server.

note: if no webserver is already running start php development server with: bash tests/travis/start_php_dev_server.sh (leave SRV_HOST_URL empty if you are using the php dev. server export SRV_HOST_URL="")
it will bind to:$SRV_HOST_NAME:$SRV_HOST_PORT


With all correctly set up, just run the tests

```
bash tests/travis/start_behat_tests.sh
```