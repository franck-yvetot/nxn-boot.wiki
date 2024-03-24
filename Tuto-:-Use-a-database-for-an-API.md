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

