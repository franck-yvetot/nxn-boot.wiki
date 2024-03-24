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

