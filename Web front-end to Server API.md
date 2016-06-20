# Client to Server REST API

# Authentication Overview

| URL                  | GET                                        | POST               | PUT              | DELETE             |
|----------------------|--------------------------------------------|--------------------|------------------|--------------------|
| /                    | Is server running?                         |                    |                  |                    |
| /login               |                                            | Login              |                  |                    |
| /logout              |                                            | Logout             |                  |                    |


# Authentication Detail

## --- **GET /** ------------------------------------------------------------

HTML message indicating if the server is running or not.

**Status: Done.**

### Response Fields:

* Running: ```OnRamp Server is running...```
* Down: ```"Sorry, the OnRamp Server does not seem to be running!"```

## --- **POST /login** ------------------------------------------------------------

Attempt Login

**Status: Done.**

### Required Request Fields:

```
{
    "password": "mypassword",
    "username": "myusername"
}
```

### Response Fields:

** Send the ```auth``` data structure with each POST, and add the ```apikey``` string to each GET request. **

```
{
    "auth": {
        "apikey": "dsf1241dsaf234gg5609",
        "session_id": 124,
        "user_id": 2,
        "username": "myusername"
    },
    "status": 0,
    "status_message": "Success"
}
```

Initial dummy accounts:

* alice -- notsecret123  (user)
* admin -- admin123  (admin)

## --- **POST /logout** ------------------------------------------------------------

### **POST**
Attempt Logout

**Status: Done.**

### Required Request Fields:

```
{
    "auth": {
        "apikey": "dsf1241dsaf234gg5609",
        "session_id": 124,
        "user_id": 2,
        "username": "myusername"
    }
}
```

### Response Fields:

```
{
    "status": 0,
    "status_message": "Success"
}
```


# Users Overview

| URL                  | GET                                        | POST               | PUT              | DELETE             |
|----------------------|--------------------------------------------|--------------------|------------------|--------------------|
| /users                | All users (Basic info)                     |                    |                  |                    |
| /users/:ID            | Full info for this user                    |                    | Update Profile   |                    |
| /users/:ID/workspaces | All workspaces for this user               |                    |                  |                    |
| /users/:ID/jobs       | All jobs for this user                     |                    |                  |                    |
|                      | ?workspace=:ID                             |                    |                  |                    |
|                      | ?pce=:ID                                   |                    |                  |                    |
|                      | ?module=:ID                                |                    |                  |                    |
|                      | ?state=:ID (may have multiple for OR)      |                    |                  |                    |


# Users Detail

## --- **GET /users** ------------------------------------------------------------

(see table above)

**Status: Done.**

### Required Request Fields:

* ```http://flux.cs.uwlax.edu/onramp/api/users/?apikey=dsf1241dsaf234gg5609```

### Response Fields:

```
{
    "status": 0,
    "status_message": "Success",
    "users": {
        "data": [
            [
                1,
                "admin",
                "Dummy Admin",
                "",
                true,
                true
            ],
            [
                2,
                "alice",
                "",
                "",
                false,
                true
            ],
            [
                3,
                "bob",
                "",
                "",
                false,
                true
            ],
            [
                4,
                "cali",
                "",
                "",
                false,
                true
            ]
        ],
        "fields": [
            "user_id",
            "username",
            "full_name",
            "email",
            "is_admin",
            "is_enabled"
        ]
    }
}
```

## --- **GET /users/:ID** ------------------------------------------------------------

(see table above)

**Status: Done.**

### Required Request Fields:

* ```http://flux.cs.uwlax.edu/onramp/api/users/2/?apikey=dsf1241dsaf234gg5609```

### Response Fields:

```
{
    "status": 0,
    "status_message": "Success",
    "users": {
        "data": [
            2,
            "alice",
            "",
            "",
            0,
            1
        ],
        "fields": [
            "user_id",
            "username",
            "full_name",
            "email",
            "is_admin",
            "is_enabled"
        ]
    }
}
```

## --- **PUT /users/:ID** ------------------------------------------------------------

(see table above)

**Status: Not Implemented.**


## --- **GET /users/:ID/workspaces** ------------------------------------------------------------

(see table above)

**Status: Done.**

### Required Request Fields:

* ```http://flux.cs.uwlax.edu/onramp/api/users/2/workspaces/?apikey=dsf1241dsaf234gg5609```

### Response Fields:

```
{
    "status": 0,
    "status_message": "Success",
    "users": {
        "data": [
            [
                1,
                "alice User Workspace"
            ],
            [
                4,
                "CS270 Workspace"
            ],
            [
                5,
                "CS441 Workspace"
            ]
        ],
        "fields": [
            "workspace_id",
            "workspace_name"
        ]
    }
}
```

## --- **GET /users/:ID/jobs** ------------------------------------------------------------

(see table above)

**Status: Done.**

### Required Request Fields:

* ```http://flux.cs.uwlax.edu/onramp/api/users/2/jobs?apikey=dsf1241dsaf234gg5609```
* ```http://flux.cs.uwlax.edu/onramp/api/users/2/jobs?apikey=dsf1241dsaf234gg5609&workspace=5&pce=1&module=2```
* ```http://flux.cs.uwlax.edu/onramp/api/users/2/jobs?apikey=dsf1241dsaf234gg5609&workspace=5&pce=1&module=2&state=0```
* ```http://flux.cs.uwlax.edu/onramp/api/users/2/jobs?apikey=dsf1241dsaf234gg5609&workspace=5&pce=1&module=2&state=1&state=0```

### Response Fields:

```
{
    "status": 0,
    "status_message": "Success",
    "users": {
        "data": [
            [
                1,
                2,
                1,
                1,
                1,
                "Run Alpha",
                0
            ],
            [
                2,
                2,
                1,
                1,
                1,
                "Run Beta",
                0
            ],
            [
                3,
                2,
                1,
                1,
                1,
                "Run Theta",
                0
            ],
            [
                10,
                2,
                4,
                1,
                1,
                "Run Alpha",
                0
            ],
            [
                13,
                2,
                5,
                1,
                2,
                "Run Alpha",
                0
            ],
            [
                15,
                2,
                5,
                2,
                1,
                "Run Theta",
                0
            ],
            [
                17,
                2,
                5,
                2,
                3,
                "Run Theta num 3",
                0
            ]
        ],
        "fields": [
            "job_id",
            "user_id",
            "workspace_id",
            "pce_id",
            "module_id",
            "job_name",
            "state"
        ]
    }
}
```


# Workspaces Overview

| URL                  | GET                                        | POST               | PUT              | DELETE             |
|----------------------|--------------------------------------------|--------------------|------------------|--------------------|
| /workspaces                    | All workspaces (Basic info)       |                    |                  |                    |
| /workspaces/:ID                | Full info for this workspace      |                    | Update Info      |                    |
| /workspaces/:ID/docs           | All doc links for this workspace  |                    |                  |                    |
| /workspaces/:ID/users          | All users in this workspace       |                    |                  |                    |
| /workspaces/:ID/pcemodulepairs | All pce/modules assigned to this workspace |           |                  |                    |
| /workspaces/:ID/jobs           | All jobs for this workspace       |                    |                  |                    |
|                      | ?user=:ID                                  |                    |                  |                    |
|                      | ?pce=:ID                                   |                    |                  |                    |
|                      | ?module=:ID                                |                    |                  |                    |
|                      | ?state=:ID (may have multiple for OR)      |                    |                  |                    |

# Workspaces Detail

## --- **GET /workspaces/** ------------------------------------------------------------

(see table above)

**Status: Done.**

### Required Request Fields:

* ```http://flux.cs.uwlax.edu/onramp/api/workspaces/?apikey=dsf1241dsaf234gg5609```

### Response Fields:

```
{
    "status": 0,
    "status_message": "Success",
    "workspaces": {
        "data": [
            [
                1,
                "alice User Workspace",
                ""
            ],
            [
                2,
                "bob User Workspace",
                ""
            ],
            [
                3,
                "cali User Workspace",
                ""
            ],
            [
                4,
                "CS270 Workspace",
                ""
            ],
            [
                5,
                "CS441 Workspace",
                ""
            ],
            [
                6,
                "CS370 Workspace",
                ""
            ]
        ],
        "fields": [
            "workspace_id",
            "workspace_name",
            "description"
        ]
    }
}
```

## --- **GET /workspaces/:ID** ------------------------------------------------------------

(see table above)

**Status: Done.**

### Required Request Fields:

* ```http://flux.cs.uwlax.edu/onramp/api/workspaces/4/?apikey=dsf1241dsaf234gg5609```

### Response Fields:

```
{
    "status": 0,
    "status_message": "Success",
    "workspaces": {
        "data": [
            4,
            "CS270 Workspace",
            ""
        ],
        "fields": [
            "workspace_id",
            "workspace_name",
            "description"
        ]
    }
}
```

## --- **PUT /workspaces/:ID** ------------------------------------------------------------

(see table above)

**Status: Not Implemented.**


## --- **GET /workspaces/:ID/docs** ------------------------------------------------------------

(see table above)

**Status: Done. Fields Not Implemented**

### Required Request Fields:

* ```http://flux.cs.uwlax.edu/onramp/api/workspaces/4/docs?apikey=dsf1241dsaf234gg5609```

### Response Fields:

```
{
    "status": 0,
    "status_message": "Success",
    "workspaces": {
        "data": null,
        "fields": null
    }
}
```

## --- **GET /workspaces/:ID/users** ------------------------------------------------------------

(see table above)

**Status: Done.**

### Required Request Fields:

* ```http://flux.cs.uwlax.edu/onramp/api/workspaces/4/users?apikey=dsf1241dsaf234gg5609```

### Response Fields:

```
{
    "status": 0,
    "status_message": "Success",
    "workspaces": {
        "data": [
            [
                "alice",
                2
            ],
            [
                "bob",
                3
            ],
            [
                "cali",
                4
            ]
        ],
        "fields": [
            "username",
            "user_id"
        ]
    }
}
```


## --- **GET /workspaces/:ID/pcemodulepairs** ------------------------------------------------------------

(see table above)

**Status: Done.**

### Required Request Fields:

* ```http://flux.cs.uwlax.edu/onramp/api/workspaces/4/pcemodulepairs?apikey=dsf1241dsaf234gg5609```

### Response Fields:

```
{
    "status": 0,
    "status_message": "Success",
    "workspaces": {
        "data": [
            [
                1,
                "PCE One",
                1,
                "MODULE AAA"
            ],
            [
                1,
                "PCE One",
                2,
                "MODULE BBB"
            ],
            [
                1,
                "PCE One",
                3,
                "MODULE CCC"
            ],
            [
                2,
                "PCE Two",
                1,
                "MODULE AAA"
            ],
            [
                2,
                "PCE Two",
                3,
                "MODULE CCC"
            ],
            [
                3,
                "PCE Three",
                2,
                "MODULE BBB"
            ]
        ],
        "fields": [
            "pce_id",
            "pce_name",
            "module_id",
            "module_name"
        ]
    }
}
```


## --- **GET /workspaces/:ID/jobs** ------------------------------------------------------------

(see table above)

**Status: Done.**

### Required Request Fields:

* ```http://flux.cs.uwlax.edu/onramp/api/workspaces/4/jobs?apikey=dsf1241dsaf234gg5609```
* ```http://flux.cs.uwlax.edu/onramp/api/workspaces/4/jobs?apikey=dsf1241dsaf234gg5609&user=2&pce=1&module=1```
* ```http://flux.cs.uwlax.edu/onramp/api/workspaces/4/jobs?apikey=dsf1241dsaf234gg5609&user=2&pce=1&module=1&state=0```
* ```http://flux.cs.uwlax.edu/onramp/api/workspaces/4/jobs?apikey=dsf1241dsaf234gg5609&user=2&pce=1&module=1&state=0&state=1```

### Response Fields:

```
{
    "status": 0,
    "status_message": "Success",
    "workspaces": {
        "data": [
            [
                10,
                2,
                4,
                1,
                1,
                "Run Alpha",
                0
            ],
            [
                11,
                3,
                4,
                1,
                1,
                "Run Beta",
                0
            ],
            [
                12,
                4,
                4,
                1,
                1,
                "Run Theta",
                0
            ]
        ],
        "fields": [
            "job_id",
            "user_id",
            "workspace_id",
            "pce_id",
            "module_id",
            "job_name",
            "state"
        ]
    }
}
```







# PCEs Overview

| URL                  | GET                                        | POST               | PUT              | DELETE             |
|----------------------|--------------------------------------------|--------------------|------------------|--------------------|
| /pces                 | All PCEs (Basic info)                      |                    |                  |                   |
| /pces/:ID             | Full info for this PCE (incl. if up/down)  |                    | Update Info      |                   |
| /pces/:ID/docs        | All doc links for this PCE                 |                    |                  |                   |
| /pces/:ID/workspaces  | All workspaces with this PCE               |                    |                  |                   |
| /pces/:ID/modules     | All modules assigned to this PCE           |                    |                  |                   |
| /pces/:ID/module/:ID  | State of a specific module on the PCE (uioptions)      |                    |                  |                   |
| /pces/:ID/jobs        | All jobs on this PCE                       |                    |                  |                   |
|                      | ?user=:ID                                  |                    |                  |                    |
|                      | ?workspace=:ID                             |                    |                  |                    |
|                      | ?module=:ID                                |                    |                  |                    |
|                      | ?state=:ID (may have multiple for OR)      |                    |                  |                    |

# PCEs Detail

## --- **GET /pces/** ------------------------------------------------------------

(see table above)

**Status: Done.**

### Required Request Fields:

* ```http://flux.cs.uwlax.edu/onramp/api/pces/?apikey=dsf1241dsaf234gg5609```

### Response Fields:

```
{
    "pces": {
        "data": [
            [
                1,
                "PCE One",
                "127.0.0.1",
                0,
                0,
                "",
                "",
                ""
            ],
            [
                2,
                "PCE Two",
                "127.0.0.1",
                0,
                0,
                "",
                "",
                ""
            ],
            [
                3,
                "PCE Three",
                "127.0.0.1",
                0,
                0,
                "",
                "",
                ""
            ]
        ],
        "fields": [
            "pce_id",
            "pce_name",
            "ip_addr",
            "ip_port",
            "state",
            "contact_info",
            "location",
            "description"
        ]
    },
    "status": 0,
    "status_message": "Success"
}
```

## --- **GET /pces/:ID** ------------------------------------------------------------

(see table above)

**Status: Done.**

### Required Request Fields:

* ```http://flux.cs.uwlax.edu/onramp/api/pces/1/?apikey=dsf1241dsaf234gg5609```

### Response Fields:

```
{
    "pces": {
        "data": [
            1,
            "PCE One",
            "127.0.0.1",
            0,
            0,
            "",
            "",
            ""
        ],
        "fields": [
            "pce_id",
            "pce_name",
            "ip_addr",
            "ip_port",
            "state",
            "contact_info",
            "location",
            "description"
        ]
    },
    "status": 0,
    "status_message": "Success"
}
```

## --- **PUT /pces/:ID** ------------------------------------------------------------

(see table above)

**Status: Not Implemented.**

## --- **GET /pces/:ID/docs** ------------------------------------------------------------

(see table above)

**Status: Done. Fields not implemented.**

### Required Request Fields:

* ```http://flux.cs.uwlax.edu/onramp/api/pces/1/docs?apikey=dsf1241dsaf234gg5609```

### Response Fields:

```
{
    "pces": {
        "data": null,
        "fields": null
    },
    "status": 0,
    "status_message": "Success"
}
```

## --- **GET /pces/:ID/workspaces** ------------------------------------------------------------

(see table above)

**Status: Done.**

### Required Request Fields:

* ```http://flux.cs.uwlax.edu/onramp/api/pces/1/workspaces?apikey=dsf1241dsaf234gg5609```

### Response Fields:

```
{
    "pces": {
        "data": [
            [
                1,
                "alice User Workspace"
            ],
            [
                2,
                "bob User Workspace"
            ],
            [
                3,
                "cali User Workspace"
            ],
            [
                4,
                "CS270 Workspace"
            ],
            [
                4,
                "CS270 Workspace"
            ],
            [
                5,
                "CS441 Workspace"
            ],
            [
                4,
                "CS270 Workspace"
            ],
            [
                6,
                "CS370 Workspace"
            ]
        ],
        "fields": [
            "workspace_id",
            "workspace_name"
        ]
    },
    "status": 0,
    "status_message": "Success"
}
```

## --- **GET /pces/:ID/modules** ------------------------------------------------------------

(see table above)

**Status: Done.**

### Required Request Fields:

* ```http://flux.cs.uwlax.edu/onramp/api/pces/1/modules?apikey=dsf1241dsaf234gg5609```

### Response Fields:

```
{
    "pces": {
        "data": [
            [
                1,
                "mpi-ring",
                4,
                "",
                1,
                "local",
                "/home/onramp/install/modules/mpi-ring",
                "Available on PCE, Deployed"
            ],
            [
                2,
                "template",
                1,
                "",
                1,
                "local",
                "/home/onramp/install/modules/template",
                "Available on PCE, Not Deployed"
            ],
            [
                3,
                "pi",
                4,
                "",
                1,
                "local",
                "/home/onramp/install/modules/pi",
                "Available on PCE, Deployed"
            ]
        ],
        "fields": [
            "module_id",
            "module_name",
            "state",
            "install_location",
            "is_visible",
            "src_location_type",
            "src_location_path",
            "state_str"
        ]
    },
    "status": 0,
    "status_message": "Success"
}
```

## --- **GET /pces/:ID/modules/:ID** ------------------------------------------------------------

(see table above)

**Status: Done.**

### Required Request Fields:

* ```http://flux.cs.uwlax.edu/onramp/api/pces/1/modules/3?apikey=dsf1241dsaf234gg5609```

### Response Fields:

Module states: (see above)

```
{
    "pces": {
        "data": [
            3,
            "pi",
            1,
            "",
            1,
            "local",
            "/home/onramp/modules/pi",
            "Available on PCE, Not Deployed"
        ],
        "fields": [
            "module_id",
            "module_name",
            "state",
            "install_location",
            "is_visible",
            "src_location_type",
            "src_location_path",
            "state_str"
        ],
        "uioptions": {
            "onramp": [
                "np",
                "nodes"
            ],
            "ring": [
                "iters",
                "work"
            ]
        }
    },
    "status": 0,
    "status_message": "Success"
}
```

## --- **GET /pces/:ID/jobs** ------------------------------------------------------------

(see table above)

**Status: Done.**

### Required Request Fields:

* ```http://flux.cs.uwlax.edu/onramp/api/pces/1/jobs?apikey=dsf1241dsaf234gg5609```
* ```http://flux.cs.uwlax.edu/onramp/api/pces/1/jobs?apikey=dsf1241dsaf234gg5609&user=3&workspace=6&module=3```
* ```http://flux.cs.uwlax.edu/onramp/api/pces/1/jobs?apikey=dsf1241dsaf234gg5609&user=3&workspace=6&module=3&state=0```
* ```http://flux.cs.uwlax.edu/onramp/api/pces/1/jobs?apikey=dsf1241dsaf234gg5609&user=3&workspace=6&module=3&state=0&state=1```

### Response Fields:

```
{
    "pces": {
        "data": [
            [
                1,
                2,
                1,
                1,
                1,
                "Run Alpha",
                0
            ],
            [
                2,
                2,
                1,
                1,
                1,
                "Run Beta",
                0
            ],
            [
                19,
                4,
                6,
                1,
                3,
                "Run Alpha",
                0
            ],
            [
                20,
                3,
                6,
                1,
                3,
                "Run Beta",
                0
            ]
        ],
        "fields": [
            "job_id",
            "user_id",
            "workspace_id",
            "pce_id",
            "module_id",
            "job_name",
            "state"
        ]
    },
    "status": 0,
    "status_message": "Success"
}
```



# Modules Overview

| URL                  | GET                                        | POST               | PUT              | DELETE             |
|----------------------|--------------------------------------------|--------------------|------------------|--------------------|
| /modules              | All modules (Basic info)                   |                    |                  |                   |
| /modules/:ID          | Full info for this Module                  |                    | Update Info      |                   |
| /modules/:ID/docs     | All doc links for this Module              |                    |                  |                   |
| /modules/:ID/pces     | All PCEs with this Module                  |                    |                  |                   |
| /modules/:ID/jobs     | All jobs on this PCE                       |                    |                  |                   |
|                      | ?user=:ID                                  |                    |                  |                    |
|                      | ?workspace=:ID                             |                    |                  |                    |
|                      | ?pce=:ID                                   |                    |                  |                    |
|                      | ?state=:ID (may have multiple for OR)      |                    |                  |                    |

# Modules Detail

## --- **GET /modules/** ------------------------------------------------------------

(see table above)

**Status: Done.**

### Required Request Fields:

* ```http://flux.cs.uwlax.edu/onramp/api/modules/?apikey=dsf1241dsaf234gg5609```

### Response Fields:

```
{
    "modules": {
        "data": [
            [
                1,
                "MODULE AAA",
                "",
                "",
                ""
            ],
            [
                2,
                "MODULE BBB",
                "",
                "",
                ""
            ],
            [
                3,
                "MODULE CCC",
                "",
                "",
                ""
            ]
        ],
        "fields": [
            "module_id",
            "module_name",
            "version",
            "src_location",
            "description"
        ]
    },
    "status": 0,
    "status_message": "Success"
}
```


## --- **GET /modules/:ID** ------------------------------------------------------------

(see table above)

**Status: Done.**

### Required Request Fields:

* ```http://flux.cs.uwlax.edu/onramp/api/modules/1/?apikey=dsf1241dsaf234gg5609```

### Response Fields:

```
{
    "modules": {
        "data": [
            1,
            "MODULE AAA",
            "",
            "",
            ""
        ],
        "fields": [
            "module_id",
            "module_name",
            "version",
            "src_location",
            "description"
        ]
    },
    "status": 0,
    "status_message": "Success"
}
```

## --- **PUT /modules/:ID** ------------------------------------------------------------

(see table above)

**Status: Not Implemented.**

## --- **GET /modules/:ID/docs** ------------------------------------------------------------

(see table above)

**Status: Done. Fields not implemented.**

### Required Request Fields:

* ```http://flux.cs.uwlax.edu/onramp/api/modules/1/docs?apikey=dsf1241dsaf234gg5609```

### Response Fields:

```
{
    "modules": {
        "data": null,
        "fields": null
    },
    "status": 0,
    "status_message": "Success"
}
```

## --- **GET /modules/:ID/pces** ------------------------------------------------------------

(see table above)

**Status: Done.**

### Required Request Fields:

* ```http://flux.cs.uwlax.edu/onramp/api/modules/1/pces?apikey=dsf1241dsaf234gg5609```

### Response Fields:

```
{
    "modules": {
        "data": [
            [
                1,
                "PCE One"
            ],
            [
                2,
                "PCE Two"
            ]
        ],
        "fields": [
            "pce_id",
            "pce_name"
        ]
    },
    "status": 0,
    "status_message": "Success"
}
```

## --- **GET /modules/:ID/jobs** ------------------------------------------------------------

(see table above)

**Status: Done.**

### Required Request Fields:

* ```http://flux.cs.uwlax.edu/onramp/api/modules/1/pces?apikey=dsf1241dsaf234gg5609```
* ```http://flux.cs.uwlax.edu/onramp/api/modules/1/pces?apikey=dsf1241dsaf234gg5609&user=3&workspace=6&pce=2```
* ```http://flux.cs.uwlax.edu/onramp/api/modules/1/pces?apikey=dsf1241dsaf234gg5609&user=3&workspace=6&pce=2&state=0```
* ```http://flux.cs.uwlax.edu/onramp/api/modules/1/pces?apikey=dsf1241dsaf234gg5609&user=3&workspace=6&pce=2&state=0&state=1```

### Response Fields:

```
{
    "modules": {
        "data": [
            [
                1,
                2,
                1,
                1,
                1,
                "Run Alpha",
                0
            ],
            [
                2,
                2,
                1,
                1,
                1,
                "Run Beta",
                0
            ],
            [
                21,
                4,
                6,
                2,
                1,
                "Run Theta",
                0
            ],
            [
                22,
                3,
                6,
                2,
                1,
                "Run Delta",
                0
            ]
        ],
        "fields": [
            "job_id",
            "user_id",
            "workspace_id",
            "pce_id",
            "module_id",
            "job_name",
            "state"
        ]
    },
    "status": 0,
    "status_message": "Success"
}
```


# States Overview

| URL                  | GET                                        |
|----------------------|--------------------------------------------|
| /states/jobs         | All Job states                             |
| /states/pces         | All PCE states                             |
| /states/modules      | All Module states                          |


# States Detail

## --- **GET /states/jobs/** ------------------------------------------------------------

(see table above)

**Status: Done.**

### Required Request Fields:

* ```http://flux.cs.uwlax.edu/onramp/api/states/jobs/?apikey=dsf1241dsaf234gg5609```

### Response Fields:

```
{
    "jobs": {
        "-1": "Launch failed",
        "-2": "Preprocess failed",
        "-3": "Schedule failed",
        "-5": "Run failed",
        "-99": "Error: Undefined",
        "0": "Unknown job id",
        "1": "Setting up launch",
        "2": "Preprocessing",
        "3": "Scheduled",
        "4": "Queued",
        "5": "Running",
        "6": "Postprocessing",
        "7": "Done"
    },
    "status": 0,
    "status_message": "Success"
}
```


## --- **GET /states/pces/** ------------------------------------------------------------

(see table above)

**Status: Done.**

### Required Request Fields:

* ```http://flux.cs.uwlax.edu/onramp/api/states/pces/?apikey=dsf1241dsaf234gg5609```

### Response Fields:

```
{
    "pces": {
        "-1": "Error: Undefined",
        "0": "Running",
        "1": "Establishing Connection",
        "2": "Down"
    },
    "status": 0,
    "status_message": "Success"
}
```

## --- **GET /states/modules/** ------------------------------------------------------------

(see table above)

**Status: Done.**

### Required Request Fields:

* ```http://flux.cs.uwlax.edu/onramp/api/states/modules/?apikey=dsf1241dsaf234gg5609```

### Response Fields:

```
{
    "modules": {
        "-2": "Error: Checkout failed",
        "-4": "Error: Deploy failed",
        "-99": "Error: Undefined",
        "0": "Not on PCE",
        "1": "Available on PCE, Not Installed",
        "2": "Checkout in progress",
        "3": "Available on PCE, Installed, Not Deployed",
        "4": "Available on PCE, Deploying",
        "5": "Available on PCE, Deploy wait for admin",
        "6": "Available on PCE, Deployed"
    },
    "status": 0,
    "status_message": "Success"
}
```

# Jobs Overview

| URL                  | GET                                        | POST               | PUT              | DELETE             |
|----------------------|--------------------------------------------|--------------------|------------------|--------------------|
| /jobs                 | All Jobs (Basic info)                      | Submit a new job   |                  |                   |
|                      | ?user=:ID                                  |                    |                  |                    |
|                      | ?workspace=:ID                             |                    |                  |                    |
|                      | ?pce=:ID                                   |                    |                  |                    |
|                      | ?module=:ID                                |                    |                  |                    |
|                      | ?state=:ID (may have multiple for OR)      |                    |                  |                    |
| /jobs/:ID             | Full info for this Job                     |                    |                  | Cancel job        |
| /jobs/:ID/data        | All data links for this Job                |                    |                  |                   |


# Jobs Detail

## --- **GET /jobs/** ------------------------------------------------------------

(see table above)

**Status: Done.**

### Required Request Fields:

* ```http://flux.cs.uwlax.edu/onramp/api/jobs/?apikey=dsf1241dsaf234gg5609```
* ```http://flux.cs.uwlax.edu/onramp/api/jobs/?apikey=dsf1241dsaf234gg5609&user=4&workspace=6&pce=2&module=1```
* ```http://flux.cs.uwlax.edu/onramp/api/jobs/?apikey=dsf1241dsaf234gg5609&user=4&workspace=6&pce=2&module=1&state=0```
* ```http://flux.cs.uwlax.edu/onramp/api/jobs/?apikey=dsf1241dsaf234gg5609&user=4&workspace=6&pce=2&module=1&state=0&state=1```

### Response Fields:

```
{
    "jobs": {
        "data": [
            [
                1,
                2,
                1,
                1,
                1,
                "Run Alpha",
                0
            ],
            [
                2,
                2,
                1,
                1,
                1,
                "Run Beta",
                0
            ],
            [
                3,
                2,
                1,
                1,
                1,
                "Run Theta",
                0
            ],
            [
                22,
                3,
                6,
                2,
                1,
                "Run Delta",
                0
            ]
        ],
        "fields": [
            "job_id",
            "user_id",
            "workspace_id",
            "pce_id",
            "module_id",
            "job_name",
            "state"
        ]
    },
    "status": 0,
    "status_message": "Success"
}
```

## --- **POST /jobs/** ------------------------------------------------------------

(see table above)

**Status: Done.**

### Required Request Fields:

* ```auth``` must contain all information from ```/login```

```
{
    "auth": {
        ... // Removed for brevity
    },
    "info": {
        "job_name": "Run Alpha 2",
        "module_id": 1,
        "pce_id": 1,
        "user_id": 2,
        "workspace_id": 1
    },
    "uioptions": {
        "onramp": {
            "nodes": 1,
            "np": 2
        },
        "ring": {
            "iters": 5,
            "work": 1
        }
    }
}
```

### Response Fields:

```

{
    "job": {
        "exists": false,
        "job_id": 14,
        "state": 1,
        "state_str": "Setting up launch"
    },
    "status": 0,
    "status_message": "Success"
}
```


## --- **GET /jobs/:ID** ------------------------------------------------------------

(see table above)

**Status: Done.**

**Question** Do you want this unzip'ed as the the GET /jobs?

### Required Request Fields:

* ```http://flux.cs.uwlax.edu/onramp/api/jobs/21/?apikey=dsf1241dsaf234gg5609```

### Response Fields:

```
{
    "jobs": {
        "job_id": 3,
        "job_name": "Run Testing 101",
        "module_id": 1,
        "output": "Process  0 of  2) [<--  1,  0,  1 -->] Start Ring!\nProcess  0 of  2) ...\n",
        "pce_id": 1,
        "state": 7,
        "state_str": "Done",
        "user_id": 2,
        "workspace_id": 1
    },
    "status": 0,
    "status_message": "Success"
}
```

## --- **DELETE /jobs/** ------------------------------------------------------------

(see table above)

**Status: Not Implemented.**



## --- **GET /jobs/:ID/data** ------------------------------------------------------------

(see table above)

**Status: Done. Fields not implemented**

### Required Request Fields:

* ```http://flux.cs.uwlax.edu/onramp/api/jobs/21/data?apikey=dsf1241dsaf234gg5609```

### Response Fields:

```
{
    "jobs": {
        "data": null,
        "fields": null
    },
    "status": 0,
    "status_message": "Success"
}
```




# Admin Overview

| URL                  | GET                                        | POST               | PUT              | DELETE             |
|----------------------|--------------------------------------------|--------------------|------------------|--------------------|
| /admin                |                                            |                    |                  |                    |
| /admin/user           |                                            | Add User           |                  |                    |
| /admin/user/:ID       |                                            |                    |                  | Delete User        |
| /admin/workspace      |                                            | Add Workspace      |                  |                    |
| /admin/workspace/:ID  |                                            |                    |                  | Delete Workspace   |
| /admin/workspace/:ID/user/:UID  |                                  | Add User to Workspace |               | Delete User from Workspace   |
| /admin/workspace/:ID/pcemodulepairs/:PCEID/:MODULEID  |            | Add PCE/Module to Workspace |         | Delete PCE/Module from Workspace   |
| /admin/pce            |                                            | Add PCE (establishes connection) |                  |                    |
| /admin/pce/:ID        |                                            |                    |                  | Delete PCE         |
| /admin/pce/:ID/module/:MODULEID | Get state of deployment          | Add Module to PCE (install/deploy) |  | Delete Module from PCE  |
| /admin/module         |                                            | Add Module         |                  |                    |
| /admin/module/:ID     |                                            |                    |                  | Delete Module      |


# Admin Detail


## --- **POST /admin/user ** ------------------------------------------------------------

(see table above)

**Status: Done.**

### Required Request Fields:

* ```auth``` must contain all information from ```/login```

```
{
    "auth": {
        ... // Removed for brevity
    },
    "username": "testing",
    "password": "123abc"
}
```

### Response Fields:

```
{
    "status": 0,
    "status_message": "Success",
    "user": {
        "exists": false,
        "id": 2
    }
}
```

## --- **DELETE /admin/user/:ID ** ------------------------------------------------------------

(see table above)

**Status: Not Implemented.**


## --- **POST /admin/workspace ** ------------------------------------------------------------

(see table above)

**Status: Done.**

### Required Request Fields:

* ```auth``` must contain all information from ```/login```

```
{
    "auth": {
        ... // Removed for brevity
    },
    "name": "User Workspace user01"
}
```

### Response Fields:

```
{
    "status": 0,
    "status_message": "Success",
    "workspace": {
        "exists": false,
        "id": 1
    }
}
```

## --- **DELETE /admin/workspace/:ID ** ------------------------------------------------------------

(see table above)

**Status: Not Implemented.**


## --- **POST /admin/workspace/:ID/user/:UID ** ------------------------------------------------------------

(see table above)

**Status: Done.**

### Required Request Fields:

* ```auth``` must contain all information from ```/login```

```
{
    "auth": {
        ... // Removed for brevity
    }
}
```

### Response Fields:

```
{
    "status": 0,
    "status_message": "Success",
    "workspace": {
        "exists": false,
        "id": 1
    }
}
```

## --- **DELETE /admin/workspace/:ID/user/:UID ** ------------------------------------------------------------

(see table above)

**Status: Not Implemented.**


## --- **POST /admin/workspace/:ID/pcemodulepairs/:PCEID/:MODULEID ** ------------------------------------------------------------

**Status: JJH To Write.**


## --- **DELETE /admin/workspace/:ID/pcemodulepairs/:PCEID/:MODULEID  ** ------------------------------------------------------------

(see table above)

**Status: Not Implemented.**



## --- **POST /admin/pce ** ------------------------------------------------------------

(see table above)

**Status: Done.**

**TODO; Allow for pem file auth**

**TODO; pce_username / pce_password not used**

### Required Request Fields:

* ```auth``` must contain all information from ```/login```

```
{
    "auth": {
        ... // Removed for brevity
    },
    "contact_info": "Someone else",
    "description": "Secret Compute Resource",
    "location": "Hidden Hallway",
    "name": "Flux",
    "pce_password": "fake123",
    "pce_username": "onramp",
    "port": 9071,
    "url": "127.0.0.1"
}
```

### Response Fields:

```
{
    "pce": {
        "exists": false,
        "id": 1,
        "state": 1
    },
    "status": 0,
    "status_message": "Success"
}
```

## --- **DELETE /admin/pce/:ID ** ------------------------------------------------------------

(see table above)

**Status: Not Implemented.**


## --- **GET /admin/pce/:ID/module/:MODULEID ** ------------------------------------------------------------

(see table above)

This will trigger the deployment of the module on the PCE

**Status: Done.**

**Note**: You may have to call this once to 'install', wait, then call it another time to 'deploy' then wait to see it become usable.
There is no harm calling this over again to check progress - progress is driven by the caller. Watch out for error states though.

### Required Request Fields:

* ```http://flux.cs.uwlax.edu/onramp/api/admin/pce/1/module/2?apikey=dsf1241dsaf234gg5609```


### Response Fields:

```
{
    "pce": {
        "data": [
            2,
            "template",
            4,
            "",
            1,
            "local",
            "/home/jjhursey/work/onramp/my_onramp/modules/template",
            "Available on PCE, Deploying"
        ],
        "fields": [
            "module_id",
            "module_name",
            "state",
            "install_location",
            "is_visible",
            "src_location_type",
            "src_location_path",
            "state_str"
        ]
    },
    "status": 0,
    "status_message": "Success"
}
```

## --- **POST /admin/pce/:ID/module/:MODULEID ** ------------------------------------------------------------

(see table above)


## --- **DELETE /admin/pce/:ID/module/:MODULEID ** ------------------------------------------------------------

(see table above)

**Status: Not Implemented.**


## --- **POST /admin/module ** ------------------------------------------------------------

(see table above)

## --- **DELETE /admin/module/:ID ** ------------------------------------------------------------

(see table above)

**Status: Not Implemented.**



## Concept

* User logs in
    * See Dashboard
    * Choose Workspace -> PCE -> Module -> Run job

* User always has a Personal Workspace
    * May have 0 or more other workspaces

## API Needs

### Access Information

* General Server Information
    * All users `GET /users`
    * All workspaces `GET /workspaces`
    * All PCEs `GET /pces`
    * All Modules `GET /modules`
    * All Jobs `GET /jobs`
* A single User
    * Get metadata (profile) `GET /users/:ID`
    * Get all Workspaces associated with this user (of which they are a member) `GET /users/:ID/workspaces`
    * Get all Jobs associated with this User (plus any of the following can constrain the search)  `GET /users/:ID/jobs`
        * associated with a Workspace `GET /users/:ID/jobs?workspace=ID`
        * associated with a PCE `GET /users/:ID/jobs?pce=ID`
        * associated with a Module `GET /users/:ID/jobs?module=ID`
        * Combination `GET /users/:ID/jobs?workspace=ID&pce=ID&module=ID`
* A single Workspace
    * Get metadata (description) `GET /workspaces/:ID`
    * Get documentation about this Workspace `GET /workspaces/:ID/doc`
    * Get all Users assigned to this Workspace `GET /workspaces/:ID/users`
    * Get all PCE/Module pairs associated with this Workspace `GET /workspaces/:ID/pcemodulepairs`
        * Get all PCEs associated with this workspace (??)
        * Get all Modules associated with this workspace (regardless of PCE) (??)
    * Get all Jobs associated with this Workspace (plus any of the following can constrain the search) `GET /workspaces/:ID/jobs`
        * associated with a User `GET /workspaces/:ID/jobs?user=ID`
        * associated with a PCE `GET /workspaces/:ID/jobs?pce=ID`
        * associated with a Module `GET /workspaces/:ID/jobs?module=ID`
        * Combination `GET /workspaces/:ID/jobs?user=ID&pce=ID&module=ID`
* A single PCE
    * Get metadata (description) `GET /pces/:ID`
    * Get documentation about this PCE `GET /pces/:ID/doc`
    * Get all Workspaces assigned to this PCE `GET /pces/:ID/workspaces`
    * Get all Modules associated with this PCE (installed or deployed) `GET /pces/:ID/modules`
    * Get all Jobs associated with this PCE (plus any of the following can constrain the search) `GET /pces/:ID/jobs`
        * associated with a User `GET /pces/:ID/jobs?user=ID`
        * associated with a Workspace `GET /pces/:ID/jobs?workspace=ID`
        * associated with a Module `GET /pces/:ID/jobs?module=ID`
        * Combination `GET /pces/:ID/jobs?user=ID&workspace=ID&module=ID`
* A single Module
    * Get metadata (description) `GET /modules/:ID`
    * Get documentation about this Module `GET /modules/:ID/doc`
    * Get all PCEs assigned to this Module (where is this module available) `GET /modules/:ID/pces`
    * Get all Jobs associated with this Module (plus any of the following can constrain the search) `GET /modules/:ID/jobs`
        * associated with a User `GET /modules/:ID/jobs?user=ID`
        * associated with a Workspace `GET /modules/:ID/jobs?workspace=ID`
        * associated with a PCE `GET /modules/:ID/jobs?pce=ID`
        * Combination `GET /modules/:ID/jobs?user=ID&workspace=ID&pce=ID`
* A single Job
    * Get metadata (includes associated User, Workspace, PCE, Module, status) `GET /jobs/:ID`
    * Get output files `GET /jobs/:ID/data`

### Actions

* Login to the OnRamp Server `POST /login`
* Edit the user profile `POST /users/:ID`
* Job
    * Submit `POST /jobs`
    * Cancel `DELETE /jobs/:ID`
* Admin
    * Create/Update/Delete (to delete replace POST with DELETE, to update replace POST with PUT)
        * Association of a User with the Server `POST /admin/user`
        * Association of a Workspace with the Server `POST /admin/workspace`
        * Association of a PCE with the Server `POST /admin/pce`
        * Association of a Module with the Server `POST /admin/module`
        * Association of a User with a Workspace `POST /admin/workspace/:WID/user/:USERID`
        * Association of a PCE/Module pair with a Workspace `POST /admin/workspace/:WID/pcemodulepairs/:PCEID/:MODULEID`
        * Association of a PCE with a Workspace (not necessarily all modules) (??) `POST /admin/workspace/:WID/:PCEID` (**Not Implemented**)
        * Association of a Module with a PCE (install and deploy) `POST /admin/pce/:PCEID/module/:MODULEID`
    * Status
        * State of PCE (is it up/down) `GET /admin/pce/:PCEID`
        * State of Module deployment on a PCE (??) `GET /admin/pce/:PCEID/module/:MODULEID`
