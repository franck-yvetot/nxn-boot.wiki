# Tutorial : add database to previous sample

## overview

We are now going to create an API (**tasks list**) that is connected to a database.

For this sample, we'll use MySQL database, then we'll show how to switch to Firebase, without changing the code.

For that, we'll use **@nxn/db** that provides : 
- **data schemas** : describing data fields, collections, etc.)
- **data models** : is a js service that provide an API for the application, which is inspired by mongoDB api (find(), fondOne, etc.). it reads dataschema and connects to a database node (MySQL or Firebase for now).
- **database handlers** : MySQL and Firebase.

## Creating a data schema

we create a new application/module "tasks" and in this application, we add a "tasks" schema:

```shell
    nxg schema tasks@tasks
```
Result:

<image src="https://github.com/franck-yvetot/nxn-boot/assets/44170458/f108a617-51c5-47e8-b105-a3a4ba55a7de" width="800px"/>

You should now have a new schema file created for you:

<image src="https://github.com/franck-yvetot/nxn-boot/assets/44170458/d532f48a-aca2-42ea-babf-22a8a4fef303" width="800px"/>

### Modify list of fields

```yaml
# ===================================================================
#
# DB Schema to be used by @nxn/db for generating queries and metadata
# metadata can be sent to front application for generating forms.
# this schema is used by a "db model" for executing queries.
#
# customise it for your needs : add your fields, and specific 
# views / queries etc.
#
# check @nxn/db for details
# ====================================================================

name: tasks
title: Tasks list manager 

# field to be used as record key
id: id

# should we use a field prefix (ex. _ in mysql to avoid forbidden names)
dbFieldPrefix: ""

# always true
outputWithoutPrefix: true

# collection name
table: tasks

fields:
  id:
    type: integer
    default: 0
    maxLength: 11
    x-show: false
    x-auto-id: true
    
  name:
    type: string

  description:
    type: string

  priority:
    type: integer
    enum:
      P1: 1
      P2: 2
      P3: 3

  assigned_to:
    type: string
    title: Assigned

# fields to include to where clause
where:
  id: true
  name: true
  assigned_to: true

# specific views : redefine here list of fields and queries for list, record etc.
views:
  list:
    fields: "*"
    where:
      id: true
      uid: true

  record:
    fields: "*"
    where:
      id: true
      uid: true

```

The schema is now ready. 

Next steps are:
- create a schema wrapper : a model
- create an API service and route for managing the tasks, and expose them as an http route.

### Create data model (js class)
```
nxg model tasks@tasks mysql en
```

Creates an entity class :
![image](https://github.com/franck-yvetot/nxn-boot/assets/44170458/63dce4ac-ea20-412f-99cb-c272cfaa3214)

and add it in the configuration:
![image](https://github.com/franck-yvetot/nxn-boot/assets/44170458/c2af10a8-f383-41be-814a-188ac35fe908)

NB. because we have provided the db used (mysql), it also adds a mysql db service.

### Create API service and route
```
nxg crud tasks@tasks
nxg route tasks@tasks
```

**Creates a service class:**

![image](https://github.com/franck-yvetot/nxn-boot/assets/44170458/b3101e2d-014e-4be1-bcc4-92653e84e9af)

**and route class**:
![image](https://github.com/franck-yvetot/nxn-boot/assets/44170458/5817e3a3-026c-4ccc-a46d-b2000ac9d67f)

## add the database

```
nxg db mysql mysql
```
nb. here we request a node "mysql" to be added for database type "mysql".
This node is added in model config.


## Configuration result
 
NB. we have removed previous sample configuration for simplicity.


```yaml
services:
  load: all
  configuration:
    tasks_locale:
      path: "@nxn/db/locale.service"
      default: en
      langs:
        en: $ref(applications/tasks/locales/en_tasks.strings)
    tasks:
      upath: tasks@tasks
    tasks@tasks:
      path: "@nxn/db/mysql.service"
      conPath: .mysql
      description: MySql
      log: true
    tasks_model:
      path: "@nxn/db/db_model.service"
      schema: $ref(applications/tasks/models/tasks.schema)
      injections:
        db: mysql
        locale: tasks_locale
    mysql:
      path: "@nxn/db/mysql.service"
      conPath: .mysql
      description: MySql
      log: true
# ---------------------
# 
# express routers
# 
# ---------------------
routes:
  # route default path
  load: "*"
  configuration:
    tasks_route:
      upath: tasks@tasks
      url: /tasks/tasks
      injections:
        tasksSce: tasks
# ---------------------
# 
# to be loaded at startup
# 
# ---------------------
run:
  load: express
```

## Modify the route to fetch data from our crud service:

open the applications/tasks/routes/tasks.routes and modify end points:

NB. you'll notice that we are using a "type" javascript version thanks to jsdoc annotations.
It is then easy to call the service using autocomplete VS Code features.

```js
       ...
        // endpoint w/ auth
        router.get('/', auth.authenticate(), async (req, res)=> 
        {
            try 
            {
                let user = req.user || {}
                let list = await this.tasksSce.list(req.query,user,true);
                res.send(list);    
            }
            catch(error) {
                let message = error.message || error;
                let code = parseInt(error.code||500, 10) || 500;
                res.status(code).send({code,error:message});
                debug.error(error.stack||error);
            }    
        });

        // endpoint w/o auth
        router.get('/:taskId', auth.authenticate(), async (req, res)=> 
        {
            try 
            {
                let user = req.user || {}
                let record = await this.tasksSce.get(req.params.taskId,user,true);
                res.send(record);    
            }
            catch(error) 
            {
                let message = error.message || error;
                let code = parseInt(error.code||500, 10) || 500;
                res.status(code).send({code,error:message});
                debug.error(error.stack||error);
            }    
        });        
```

## add database credentials

You can use a secret (for example in Google Secret manager) or use a file .mysql that is located in the project.
If you choose the latter version, please make sur you have setup your gitignore file so that the credentials are not exposed in you repository.

For this example, we'll use a file (that will be mounted from a secret in production server).

Add this file in the root of the project, or under /client_data/default

**Use this format:**

**/client_data/default/.mysql**
```
MYSQL_USER: user1
MYSQL_PWD: xxxx
MYSQL_DB: nxn_sample
MYSQL_HOST: localhost
MYSQL_POOL: true
```
