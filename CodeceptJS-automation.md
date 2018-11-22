Welcome to the CodeceptJS automation wiki!

Documentation: https://codecept.io/

# How to run
## Step1:
Open a terminal into the project:
run: webdriver-manager update
run: webdriver-manager start
## Step 2:
Open another terminal
cd into the test folder

run:*  `codeceptjs run --config config/test_nonheadless_conf.json`     (runs in non-headless mode)

    * `codeceptjs run --config config/test_nonheadless_conf.json --steps` (handy for debugging) 
