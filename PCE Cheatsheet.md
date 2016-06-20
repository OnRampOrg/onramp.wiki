# Installation

    $ git clone onramp
    $ cd onramp/pce
    $ ./onramp_pce_setup.py


# PCE Server Control

### Start Server

    $ cd onramp/pce
    $ ./onramp_pce_service.py start

### Restart Server

Work is needed here; conf should be reloaded from onramp_pce_config.ini on
restart, but currently is not.

    $ cd onramp/pce
    $ ./onramp_pce_service.py restart

### Stop Server

    $ cd onramp/pce
    $ ./onramp_pce_service.py stop

### Get Server Status (Not yet implemented)

    $ cd onramp/pce
    $ ./onramp_pce_service.py status

### Execute Shell in Server Environment

    $ cd onramp/pce
    $ ./onramp_pce_service.py shell

### Install Educational Module

    $ cd onramp/pce
    $ ./onramp_pce_service.py modinstall [-h,--help] [-v,--verbose] {local} source_path install_parent_folder mod_id mod_name

### Deploy Educational Module

    $ cd onramp/pce
    $ ./onramp_pce_service.py modinstall [-h,--help] [-v,--verbose] mod_id

### Launch job

    $ cd onramp/pce
    $ ./onramp_pce_service.py joblaunch [-h,--help] [-v,--verbose] job_id mod_id username run_name

### Test Educational Module

    $ cd onramp/pce
    $ ./onramp_pce_service.py modtest [-v,--verbose] MOD_TEST_INI

Deploys and launches job as configured in MOD_TEST_INI. Calls
```module/bin/onramp_*``` scripts as they are called when executed by the PCE.
For params that would normally be placed by the PCE server into the file
```module/onramp_runparams.ini```, see the custom_runparams option in the
example MOD_TEST_INI file.

Example MOD_TEST_INI:

    #
    # A Testing configuration file for module developers
    # This file does not need to be in the exported module
    #

    #
    # How to use:
    # 1) Setup the tools (may only have to do this once per onramp instance)
    #  $$ cd onramp/pce
    #  $$ ./onramp_pce_setup
    #  -- Note this may take a while as it need to download packages --
    #
    # 2) Complete this test file
    #
    # 3) Run the test file (must be from the onramp/pce directory)
    #  $$ ./onramp_pce_service.py modtest src/testing/testmodule/testing/modtest.ini
    #


    # module_path/deploy_path must be absolute or relative to onramp/pce.
    # deploy_path must not exist when test is run.
    module_path=src/testing/testmodule  # Module root folder
    deploy_path=src/testing/deploy   # Folder to deploy to

    # Batch scheduler (current options: SLURM)
    batch_scheduler=SLURM

    # Number of tasks to configure in batch script
    num_tasks=4

    # Number of seconds to wait between successive results check calls after job
    # is scheduled. If blank, 5 seconds.
    results_check_sleep=

    # Test script hooks: if any of the following are given, that test script will
    # be called at the indicated time. Script will be called with module root dir
    # as CWD. Must be absolute or relaitve to module root folder.
    post_deploy_test=testing/deploy_check.py
    post_preprocess_test=
    post_launch_test=
    post_status_test=
    post_postprocess_test=

    # INI containing simiulated user entries. Keys/values will be used to populate
    # onramp_runparams.ini. Must be absolute or relative to module root folder.
    custom_runparams=testing/dummy_runparams.ini

    # If True, remove deploy_path when test is finished:
    cleanup=false

Example Test script for test script hook:

    """Example module test post_deploy_test script.
    Any valid python can be here. 'print' anything needed to be seen by test runner.
    To signal an error (which will end the module test):

        import sys
        sys.exit(error_code)    # Where error_code != 0
    Note: Indication of error is not required, that is, if it's desired that the
        module test keeps executing on the discovered error, simply return with
        exit code 0.
    """
    import os, sys

    print 'deploy_check.py running...'
    print os.getcwd()

    files = ['bin/onramp_preprocess.py',
             'bin/onramp_run.py',
             'bin/onramp_status.py',
             'bin/onramp_postprocess.py']

    for f in files:
        if not os.path.isfile(f):
            print 'Required file missing: %s' % f
            sys.exit(-1)

    if os.path.isdir('onramp'):
        print 'Module contents include forbidden dir: onramp/.'
        sys.exit(-1)

    print 'deploy_check.py passes.'

```onramp/pce/src/testing/testmodule``` is a simple module for testing that contains the above
example MOD_TEST_INI and test script for test script hook. It can be run by:

    $ ./onramp_pce_service.py modtest src/testing/testmodule/testing/modtest.ini

# Logging

### Locations
These are configurable, but currently set to:

+ Access: onramp/pce/log/access.log
+ Errors caught by cherrypy: onramp/pce/log/cherrypy_error.log
+ OnRamp output: onramp/pce/log/onramp.log

### Conventions
+ ERROR: onramp/pce/system errors
+ WARN: errors caused by the user
+ INFO: File/job/user creation/deletion, logins, etc.
+ DEBUG: Execution location, anything to assist with tracing, etc.

### Access

From any module running in the same context as RESTService.py, to get access to
the OnRamp logger (the one that writes, by default, to pce/log/onramp.log),
call:

    import logging
    logger = logging.getLogger('onramp')

Then, to write to the log:

    logger.info("I'm writing to the onramp log!")
    logger.error('Uh oh...')

# Testing

Tests should be run in an independent clone of the repo. Some of the tests
currently alter the file structrue of the installation they are run in and could
corrupt existing user and module info in the environment.

Once more functionality is implemented and more tests are written, test
environment setup will likely be updated to not require an independent clone.
This will be better accomplished when more tests are written because
requirements of the environment will then be more thoroughly understood.

To execute testing:

    $ git clone onramp
    $ cd onramp/pce
    $ ./onramp_pce_setup.py
    $ ./onramp_pce_service.py start
    $ cd src/testing
    $ ./test_pce.py
