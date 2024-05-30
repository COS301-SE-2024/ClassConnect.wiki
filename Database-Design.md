# Database Design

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
  "picture": "String",
  "role": "String",
  "organizations": ["ObjectId"],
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
  "surname": "Doe"
  "username": "johndoe",
  "email": "johndoe@example.com",
  "password": "$2a$10$EixZaYVK1fsbw1ZfbX3OXe.PkQ8ffxJzQqxlrW.RyWqHG2F8POjGm",
  "picture": "www.image.com",
  "role": "admin",
  "organizations": ["60d21b4967d0d8992e610c86"],
  "workspaces": ["60d21b4c67d0d8992e610c87"],
  "createdAt": "2023-01-01T00:00:00.000Z",
  "updatedAt": "2023-01-01T00:00:00.000Z"
}
```

## Organizations Collection

### Schema:

```json
{
  "_id": "ObjectId",
  "name": "String",
  "picture": "String",
  "createdBy": "ObjectId",
  "users": ["ObjectId"],
  "createdAt": "Date",
  "updatedAt": "Date"
}
```

### Example Document:

```json
{
  "_id": "60d21b4967d0d8992e610c86",
  "name": "Tech Corp",
  "picture": "www.image.com",
  "createdBy": "60d21b4667d0d8992e610c85",
  "userIds": ["60d21b4667d0d8992e610c85"],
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
  "picture": "String"
  "organization": "ObjectId",
  "createdBy": "ObjectId",
  "users": ["ObjectId"],
  "createdAt": "Date",
  "updatedAt": "Date"
}
```

### Example Document:
```json
{
  "_id": "60d21b4c67d0d8992e610c87",
  "name": "Development",
  "picture": "www.image.com",
  "organization": "60d21b4967d0d8992e610c86",
  "createdBy": "60d21b4667d0d8992e610c85",
  "users": ["60d21b4667d0d8992e610c85"],
  "createdAt": "2023-01-01T00:00:00.000Z",
  "updatedAt": "2023-01-01T00:00:00.000Z"
}
```

## Relationships

**User Roles**: Each user has a role field indicating their role (admin, lecturer, student).

**Organizations**: Organizations are created by users, indicated by the `createdBy` field, which references the `_id` of a user in the users collection. The users array in the organizations collection stores references to users belonging to the organization.

**Workspaces**: Workspaces belong to organizations, indicated by the `organization` field, and are created by users, indicated by the `createdBy` field. The users array in the workspaces collection stores references to users belonging to the workspace.

**User Associations**: The organizations and workspaces arrays in the users collection store references to organizations and workspaces the user is associated with.