# Plan

| URL             | GET                                        | POST               | PUT           | DELETE             |
|-----------------|--------------------------------------------|--------------------|---------------|--------------------|
| modules/        | Get list of modules                        | Install new module |               |                    |
| modules/MOD_ID/ | Get info/status about particular module    | Deploy module      | Update module | Remove module      |
| jobs/           |                                            | Launch new job     |               |                    |
| jobs/JOB_ID     | Get status/results for particular job      |                    | Update job    | Remove job/results |
| users/          | Get list of users                          | Add new user       |               |                    |
| users/USER_ID   | Get user info (can include user job links) |                    | Update user   | Remove user        |
| login/          |                                            | Auth user          |               |                    |
| cluster/        | Get cluster attrs/status/etc.              |                    |               |                    |
| api/            | Get enumeration of all endpoints           |                    |               |                    |

# Endpoints (Status as of 4 Aug 2015)

## --- **modules/** ------------------------------------------------------------

### **GET**
Return a list of all installed educational modules.

**Status: Merged.**

####Response Fields:

+ **status_code**:
    + *0*: Success
+ **status_msg** - Indication of result/error
+ **modules** - List of modules on the system at the 'Checkout in progress'
                state or higher. Each module contains attrs identical to what's
                returned in *GET modules/MOD_ID/*.

### **GET modules/?state=Available**
Return a list of all installed educational modules.

**Status: Merged.**

####Response Fields:

+ **status_code**:
    + *0*: Success
+ **status_msg** - Indication of result/error
+ **modules** - List of shipped modules on the system. Each module contains
                attrs identical to what's returned in *GET modules/MOD_ID/*

### **POST**
Clone/upload and deploy a new educational module.

**Status: Merged.**

####Required Request Fields:

+ **mod_id**: Id to represent the new module
+ **mod_name**: Human-readable repr of new module (used only for folder
    structure)
+ **source_location**: Dictionary with the following fields:
    + **type**: Indication of URI type. Currently, must be 'local'
    + **path**: URI path

####Response Fields:

+ **status_code**:
    + *0*: Success
    + *-8*: Invalid request parameters
    + *-9*: Inputspec file not found
+ **status_msg** - Indication of result/error

## --- **modules/*MOD_ID*/** ----------------------------------------------

### **GET**
Return status of module corresponding to MOD_ID.

**Status: Merged.**

####Response Fields:

+ **status_code**:
    + *0*: Success
+ **status_msg** - Indication of result/error
+ **module** - Educational module attrs:
    + *mod_id* - Module ID
    + *mod_name* - Module name
    + *installed_path* - Path module is checked out/installed to
    + *state* - One of: 'Does not exist', 'Available', 'Checkout in progress',
                        'Checkout failed', 'Installed', 'Deploy in progress',
                        'Deploy failed', 'Module ready', 'Admin required'
    + *error* - Detailed explanation of state if applicable/necessary
    + *source_location* - Location module was checked out from
        + *type* - Currently must be 'local'
        + *path* - Path to resource at source location
    + *uioptions* - Dict representation of module's config/onramp_uioptions.spec file

### **POST**
Deploy the indicated module.

**Status: Merged.**

####Response Fields:

+ **status_code**:
    + *0*: Success
    + *-2*: Module not installed
    + *-8*: Invalid module ID
+ **status_msg** - Indication of result/error

### **PUT**
Update the specified educational module.

**Status: Stub merged, functionality not yet implemented.**

+ **status_code**:
    + *0*: Success
+ **status_msg** - Indication of result/error

### **DELETE**
Delete the specified educational module.

**Status: Stub merged, functionality pull requested.**

+ **status_code**:
    + *0*: Success
+ **status_msg** - Indication of result/error

## --- **jobs/** ---------------------------------------------------------------

### **POST**
Launch a new job.

**Status: Pull-requested.**

####Required Request Fields:
+ **username**: Username of user submitting job
+ **mod_id**: Id of module to be run
+ **job_id**: Id to represent the new job
+ **run_name**: Human-readable label for job run

####Response Fields:
+ **status_code**:
    + *0*: Job launched
    + *-8*: Invalid request parameters
    + *-9*: Inputspec file not found
+ **status_msg** - Indication of result/error

## --- **jobs/*JOB_ID*/** ------------------------------------------------------

### **GET**
Get status/results/info about particular job.

**Status: Merged.**

+ **status_code**:
    + *0*: Success
+ **status_msg** - Indication of result/error
+ **job** - Job attrs:
    + *job_id* - Id for job given by OnRamp
    + *mod_id* - Id for module job is running
    + *username* - Username of user launching job
    + *run_name* - Human-readable identifier for job run
    + *state* - One of: 'Setting up launch', 'Launch failed', 'Preprocessing',
                        'Preprocess failed', 'Schedule failed', 'Scheduled',
                        'Queued', 'Run failed', 'Running', 'Postprocessing',
                        'Done'
    + *error* - Detailed indication of error when applicable/possible
    + *scheduler_job_num* - Id for job given by scheduler
    + *mod_status_output* - Output from bin/onramp_status.py
    + *output* - Contents of output.txt
    + *visible_files* - List of dictionaries corresponding to available visible files with the following fields:
         + name - Name of the file
         + size - Size, in bytes, of the file
         + URL - URL, relative to host:port of the PCE, that the file is available at

### **PUT**
Update/rerun/etc. a particular job.

**Status: Stub merged, functionality not yet implemented.**

+ **status_code**:
    + *0*: Success
+ **status_msg** - Indication of result/error

### **DELETE**
Cancel a particular job and/or remove job info.

**Status: Stub merged, functionality pull requested.**

+ **status_code**:
    + *0*: Success
+ **status_msg** - Indication of result/error

## --- **cluster/** ------------------------------------------------------------

### **GET**
Get cluster attrs/status/etc.

**Status: Stub merged, functionality not yet implemented.**

+ **status_code**:
    + *0*: Success
+ **status_msg** - Indication of result/error
