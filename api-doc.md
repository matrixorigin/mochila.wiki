# API Documentation
## /auth
### /credentials
#### Methods: POST, GET
- GET
    - This endpoint is used to check if there is an established connection and dbname is defined
    - Parameters: None
    - Response: {"loggedin": bool}

- POST
    - This endpoint is used to set the host, port, username, password of connection, and return the status of an attempted connect
    - Parameters: {"host": str, "port": str that can be converted to int, "username": str, "password": str}
    - Response: {"valid": bool}

### /dbselect
#### Methods: GET, POST
- GET
    - This endpoint is used to run "show databases;" SQL on the connected database, and return a list of db options to the user
    - Parameters: None
    - Response: {"data": [list of dbnames]}

- POST
    - This endpoint is used to set the dbname global variable and attempt a new connection to the specified database
    - Parameters: {"dbname": str}
    - Response: {"valid": bool}

## /main/exploration
### /sidebar
#### Methods: GET
- GET
    - This endpoint is used to get the table and column structure of the database
    - Parameters: None
    - Response: [("tablename", [list of column names]), ...]
### /mainview:
#### Methods: GET
- GET
    - This endpoint is used to run the select and get the mainview results of the query specified via settings the sqlfilters and vglfilters global variables
    - Parameters: None
    - Response: {"valid": bool, "error": str, "data": dict, "spec": dict}
### /filters
#### Methods: POST
- POST
    - This endpoint is used to set the filters specified by the user
    - Parameters: {"select": list, "from": str, "where": list, "group_by": list, "having": list, "order_by": list, "mark": str}
    - Response: {"valid": bool}