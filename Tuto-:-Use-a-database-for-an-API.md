# Tutorial : add database to previous sample

## overview

We are now going to create an API (**tasks list**) that is connected to a database.

For this sample, we'll use MySQL database, then we'll show how to switch to Firebase, without changing the code.

For that, we'll use **@nxn/db** that provides : 
- **data schemas** : describing data fields, collections, etc.)
- data models : is a js service that provide an API for the application, which is inspired by mongoDB api (find(), fondOne, etc.). it reads dataschema and connects to a database node (MySQL or Firebase for now).
- database handlers : MySQL and Firebase.

## Creating a data schema
