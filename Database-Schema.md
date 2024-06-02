Here is the updated schema and example documents with "organisation" spelled with an "s":

## Users Collection

### Schema:

```json
{
  "_id": "ObjectId",
  "name": "String",
  "surname": "String",
  "username": "String",
  "email": "String",
  "password": "String",
  "image": "String",
  "role": "String",
  "organisations": ["ObjectId"],
  "workspaces": ["ObjectId"],
  "createdAt": "Date",
  "updatedAt": "Date"
}
```


## Organisations Collection

### Schema:

```json
{
  "_id": "ObjectId",
  "name": "String",
  "image": "String",
  "createdBy": "ObjectId",
  "createdAt": "Date",
  "updatedAt": "Date"
}
```


## Workspaces Collection

### Schema:

```json
{
  "_id": "ObjectId",
  "name": "String",
  "image": "String",
  "owner": "ObjectId",
  "organisation": "ObjectId",
  "createdAt": "Date",
  "updatedAt": "Date"
}
```
