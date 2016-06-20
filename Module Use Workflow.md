# Module Use Workflow - OLD

Author: Samantha Foley  
Date: 6/10/15

*This document describes the workflow an **user** would use a module on a particular PCE*

Preconditions:

  - *the **user** has access to the PCE*
  - *the module exists*
  - *the module is deployed and visible*

 ---

### Setup a run

1. *On the web interface:* user establishes a connection with the PCE with which she would like to interact.
2. *On the web interface:* user selects the "Launch Job" view.
2. *On the web interface:* user selects the module she wishes to run.
3. *On the web interface:* user sets the parameters of that run.  
    The parameters can be of various types and pertain to different aspects of a job launch.  
    * **Run Name** - directory for the run
    * *Batch script params* - anything that the batch scheduler needs to know (e.g., output file name, number of nodes, number of cores)
    *  *run params* - anything that MPI or whatever is launching the job should know (e.g., number of processes).  These are things that are needed for the onramp_run.py script.  May just need values specified in the *batch script params* and those can just be reused.
    *  *Application params* - parameters for the application itself (e.g., block size, input files, number of particles)

    These parameters need to be validated before being sent to the PCE.  Use `configspec` file for module to make sure the values are reasonable.  Produce an error with a hint as to how to make the parameters make sense.  Only allow button for launching the job to be clicked after all necessary fields are filled and valid.

4. *On the web interface:* user hits the launch button.  The web server will do a final check of the parameters.  If the parameters pass the check, the config file is produced and sent to the PCE via a REST call.  If not, the user is given an error message.


### Launching a job on the PCE

1. *On the PCE:* If the module does not exist in the user's workspace, fork from the `Modules` directory.  If the current version is out of date, overwrite the existing version.
    * **Future Work** : We may want the ability to keep multiple versions *live* for this user at the same time.

2. *On the PCE:* If a run directory with the same name exists, send an error to the server and abort.  If not, create the directory and export the module from user's copy to this run directory.
    * **Future Work** : We may want the ability to reuse the same directory to *continue* a run from the previous progress.
3. *On the PCE:* copy config file for run that was created on the server to a well-known location in the run directory.
4. *On the PCE:* run `onramp_preprocess.py`
5. *On the PCE:* build the launch script.  This will involve creating a file with the following contents:
    * prolog - the batch script directives and other stuff needed to set up an onramp job
    * execution of `onramp_run.py`
    * epilog - any other cleanup or post reporting activities for onramp jobs
6. *On the PCE:* Submit launch script to the queue.  Send "submitted" message to server.


### Check Status

1. *On the web interface:* user establishes a connection with the PCE with which she would like to interact.
2. *On the web interface:* user selects the "Check Status" view.
3. *On the web interface:* user sees the last information about her runs on this PCE along with a timestamp.  User must click "Get Status" button to refresh the results.
4. *On the web interface:* user clicks the "Get Status" button to get new information from the PCE.  The web server generates a REST call to the PCE to get the status of jobs for this user.
5. *On the PCE:* the status of jobs launched by the specified user are queried and the status of each job is returned to the user.  The status can be "Queued", "Running", or "Done".  If the job is done, and this is the first detection of the job being finished, the `onramp_postprocess.py` is executed in the run directory. The `onramp_status.py` script is run whenever status is required and the job is not "Queued" - this script allows the module to specify additoinal details about the state (e.g., Step 100 of 1000 completed).
6. *On the web interface:* if a job is in the "Done" state, show a button to go directly to the "View Results" page for that run.

### View Results

1. *On the web interface:* user establishes a connection with the PCE with which she would like to interact.
2. *On the web interface:* user selects the "View Results" view.
3. *On the web interface:* user selects the run she wishes to view.  A REST call is sent to the PCE to retrieve all of the output files for this run.  If the user currently has output files residing in her output files space on the server, they are deleted to make room for the new files.  Only one set of output files per user may reside on the server.
4. *On the PCE:* the output files that are specified in the configuration file for the module as "visible" are sent to the server.
5. *On the web server:* the requested output files are placed in the user's output file workspace on the server for viewing.
6. *On the web interface:* user is shown the console output in the window.  A list of links to the other output files is shown, as well as a button to download all the files.
7. *On the web interface:* user is also shown buttons to "Relaunch" and "Remove" the run.  The "Relaunch" will take the user back to the "Launch Job" view with the parameters repopulated with the values from the launch.  The "Remove" button will remove the job from the onramp database and send a REST call to the PCE to mark the run directory for cleanup.
