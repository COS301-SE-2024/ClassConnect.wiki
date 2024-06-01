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

### Example Document:

```json
{
  "_id": "60d21b4667d0d8992e610c85",
  "name": "John",
  "surname": "Doe",
  "username": "johndoe",
  "email": "johndoe@example.com",
  "password": "$2a$10$EixZaYVK1fsbw1ZfbX3OXe.PkQ8ffxJzQqxlrW.RyWqHG2F8POjGm",
  "image": "www.image.com",
  "role": "admin",
  "organisations": ["60d21b4967d0d8992e610c86"],
  "workspaces": ["60d21b4c67d0d8992e610c87"],
  "createdAt": "2023-01-01T00:00:00.000Z",
  "updatedAt": "2023-01-01T00:00:00.000Z"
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

### Example Document:

```json
{
  "_id": "60d21b4967d0d8992e610c86",
  "name": "Tech Corp",
  "image": "www.image.com",
  "createdBy": "60d21b4667d0d8992e610c85",
  "createdAt": "2023-01-01T00:00:00.000Z",
  "updatedAt": "2023-01-01T00:00:00.000Z"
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

### Example Document:

```json
{
  "_id": "60d21b4c67d0d8992e610c87",
  "name": "Development",
  "image": "www.image.com",
  "owner": "60d21b4667d0d8992e610c85",
  "organisation": "60d21b4967d0d8992e610c86",
  "createdAt": "2023-01-01T00:00:00.000Z",
  "updatedAt": "2023-01-01T00:00:00.000Z"
}
```