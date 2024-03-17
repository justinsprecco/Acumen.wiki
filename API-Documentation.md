# API Documentation

Welcome to the API documentation for our project. Here you will find detailed information about the available API endpoints, including request methods, required parameters, and sample responses.

## Base URL

All API requests should be made to the base URL: `https://localhost:3000/api`

## Auth Endpoints

### Register User

Registers a user in the user management system.

#### HTTP Request

`POST /auth/register`

#### Request Body

```json
{
    "username": "example_user",
    "email": "example@email.com",
    "password": "password"
}
```

#### Success Response

- **Code**: 201 Created
- **Content**:
```json
{
    "success": true,
    "data": {
        "userId": 1
    }
}
```

#### Error Response

- **Code**: 500 Internal Server Error
- **Content**:
```json
{
    "success": false,
    "error": "Error: Message"
}
```

### Login User

Login User to the user management system.

#### HTTP Request

`POST /auth/login`

#### Request Body

```json
{
    "username": "example_user",
    "password": "password"
}
```

#### Success Response

- **Code**: 200 OK
- **Content**:
```json
{
    "success": true,
    "data": {
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9"
    }
}
```

#### Error Response

- **Code**: 500 Internal Server Error
- **Content**:
```json
{
    "success": false,
    "error": "Error: Message"
}
```

## Project Endpoints

### Add Project

Add a new project.

#### HTTP Request

`POST /project`

#### Request Body

```json
{
    "name": "Example Project",
    "description": "Example Project Description"
}
```

#### Success Response

- **Code**: 201 Created
- **Content**:
```json
{
    "success": true,
    "data": {
        "project": {
            "name": "Example Project",
            "description": "Example Project Description",
            "tasks": [],
            "_id": "65f497db055927a0ddc9da4e",
            "creationDate": "2024-03-15T18:47:55.030Z",
            "__v": 0
        }
    }
}
```

#### Error Response

- **Code**: 500 Internal Server Error
- **Content**:
```json
{
    "success": false,
    "error": "Error: Message"
}
```

### Get All Projects

Get all projects.

#### HTTP Request

`GET /project`

#### Success Response

- **Code**: 200 OK
- **Content**:
```json
{
    "success": true,
    "data": {
        "projects": [
            {
                "_id": "65f32ad2e19567a422d6f135",
                "name": "First Project",
                "description": "This is my first project",
                "tasks": [
                    "65f32d290ba9a66c4befc0bc",
                    "65f32d50b80e8c1d17d2c70d",
                    "65f47aed0cb9af622aef389d"
                ],
                "creationDate": "2024-03-14T16:50:26.217Z",
                "__v": 3
            },
            {
                "_id": "65f497db055927a0ddc9da4e",
                "name": "Another Project",
                "description": "This is another new project",
                "tasks": [],
                "creationDate": "2024-03-15T18:47:55.030Z",
                "__v": 0
            }
        ]
    }
}
```

#### Error Response

- **Code**: 500 Internal Server Error
- **Content**:
```json
{
    "success": false,
    "error": "Error: Message"
}
```

### Get Project By Id

Get a project by its id.

#### HTTP Request

`GET /project/:id`

#### URL Parameters

- `id` (string): Required. ID of the project.

Example request URL: `/api/project/65f32ad2e19567a422d6f135`

#### Success Response

- **Code**: 200 OK
- **Content**:
```json
{
    "success": true,
    "data": {
        "project": {
            "_id": "65f32ad2e19567a422d6f135",
            "name": "First Project",
            "description": "This is my first project",
            "tasks": [
                "65f32d290ba9a66c4befc0bc",
                "65f32d50b80e8c1d17d2c70d",
                "65f47aed0cb9af622aef389d"
            ],
            "creationDate": "2024-03-14T16:50:26.217Z",
            "__v": 3
        }
    }
}
```

#### Error Response

- **Code**: 500 Internal Server Error
- **Content**:
```json
{
    "success": false,
    "error": "Error: Message"
}
```

### Get Project Tasks By Id

Get all tasks for project.

#### HTTP Request
`GET /:id/tasks

#### URL Parameters

- `id` (string): Required. ID of the project.

Example request URL: `/api/project/65f32ad2e19567a422d6f135/tasks`

#### Success Response

- **Code**: 200 OK
- **Content**:
```json
{
    "success": true,
    "data": {
        "tasks": [
            {
                "_id": "65f49f4ad2707177c98cc8d2",
                "name": "New task",
                "description": "This is a new task for this project",
                "project": "65f497db055927a0ddc9da4e",
                "creationDate": "2024-03-15T19:19:38.519Z",
                "__v": 0
            },
            {
                "_id": "65f4a1c2bce60824a1d2ea23",
                "name": "Newest task",
                "description": "This is a new task for this project",
                "project": "65f497db055927a0ddc9da4e",
                "creationDate": "2024-03-15T19:30:10.028Z",
                "__v": 0
            }
        ]
    }
}
```

#### Error Response

- **Code**: 500 Internal Server Error
- **Content**:
```json
{
    "success": false,
    "error": "Error: Message"
}
```

### Update Project By Id

Update a project by its id.

#### HTTP Request

`PATCH /project/:id`

#### URL Parameters

- `id` (string): Required. ID of the task.

Example request URL: `/api/task/65f76503451b5788a9f422e9`

#### Request Body

```json
{
    "name": "Updated Project Name",
    "description": "Updated Description"
}
```

#### Success Response

- **Code**: 200 OK
- **Content**:
```json
{
    "success": true,
    "data": {
        "project": {
            "_id": "65f76503451b5788a9f422e9",
            "name": "Updated Project Name",
            "description": "Updated Description",
            "tasks": [],
            "creationDate": "2024-03-17T21:47:47.056Z",
            "__v": 0
        }
    }
}
```

#### Error Response

- **Code**: 500 Internal Server Error
- **Content**:
```json
{
    "success": false,
    "error": "Error: Message"
}
```

### Delete Project By Id

Delete a project by its id.

#### HTTP Request

`DEL /project`

#### URL Parameters

- `id` (string): Required. ID of the project.

Example request URL: `/api/project/65f32ad2e19567a422d6f135`

#### Success Response

- **Code**: 200 OK
- **Content**:
```json
{
    "success": true,
    "data": {
        "project": {
            "_id": "65f32ad2e19567a422d6f135",
            "name": "First Project",
            "description": "This is my first project",
            "tasks": [
                "65f32d290ba9a66c4befc0bc",
                "65f32d50b80e8c1d17d2c70d",
                "65f47aed0cb9af622aef389d"
            ],
            "creationDate": "2024-03-14T16:50:26.217Z",
            "__v": 3
        }
    }
}
```

#### Error Response

- **Code**: 500 Internal Server Error
- **Content**:
```json
{
    "success": false,
    "error": "Error: Message"
}
```
## Task Endpoints

### Create Task

Create a task for project.

#### HTTP Request

`POST /task`

#### Request Body

```json
{
    "projectId": "65f497db055927a0ddc9da4e",
    "name": "Test task",
    "description": "This is a new test task for this project"
}
```

#### Success Response

- **Code**: 201 Created
- **Content**:
```json
{
    "success": true,
    "data": {
        "task": {
            "name": "Test task",
            "description": "This is a new test task for this project",
            "project": "65f497db055927a0ddc9da4e",
            "_id": "65f75e56fbcc3312c38b1926",
            "creationDate": "2024-03-17T21:19:18.358Z",
            "__v": 0
        }
    }
}
```

#### Error Response

- **Code**: 500 Internal Server Error
- **Content**:
```json
{
    "success": false,
    "error": "Error: Message"
}
```

### Get Task By Id

Get a task by its id.

#### HTTP Request

`GET /task/:id`

#### URL Parameters

- `id` (string): Required. ID of the task.

Example request URL: `/api/task/65f49dd53565222a2a991304`

#### Success Response

- **Code**: 200 OK
- **Content**:
```json
{
    "success": true,
    "data": {
        "task": {
            "_id": "65f49dd53565222a2a991304",
            "name": "Updated Task",
            "description": "This is a new task for this project",
            "project": "65f497db055927a0ddc9da4e",
            "creationDate": "2024-03-15T19:13:25.777Z",
            "__v": 0
        }
    }
}
```

#### Error Response

- **Code**: 500 Internal Server Error
- **Content**:
```json
{
    "success": false,
    "error": "Error: Message"
}
```

### Update Task By Id

Update a task by its id.

#### HTTP Request

`PATCH /task/:id`

#### URL Parameters

- `id` (string): Required. ID of the task.

Example request URL: `/api/task/65f49dd53565222a2a991304`

#### Request Body

```json
{
    "name": "Updated Task",
    "description": "New Description"
}
```

#### Success Response

- **Code**: 200 OK
- **Content**:
```json
{
    "success": true,
    "data": {
        "task": {
            "_id": "65f49dd53565222a2a991304",
            "name": "Updated Task",
            "description": "New Description",
            "project": "65f497db055927a0ddc9da4e",
            "creationDate": "2024-03-15T19:13:25.777Z",
            "__v": 0
        }
    }
}
```

#### Error Response

- **Code**: 500 Internal Server Error
- **Content**:
```json
{
    "success": false,
    "error": "Error: Message"
}
```

### Delete Task By Id

Delete a task by its id.

#### HTTP Request

`DEL /task/:id`

#### URL Parameters

- `id` (string): Required. ID of the task.

Example request URL: `/api/task/65f49dd53565222a2a991304`

#### Success Response

- **Code**: 200 OK
- **Content**:
```json
{
    "success": true,
    "data": {
        "task": {
            "_id": "65f49dd53565222a2a991304",
            "name": "Updated Task",
            "description": "New Description",
            "project": "65f497db055927a0ddc9da4e",
            "creationDate": "2024-03-15T19:13:25.777Z",
            "__v": 0
        }
    }
}
```

#### Error Response

- **Code**: 500 Internal Server Error
- **Content**:
```json
{
    "success": false,
    "error": "Error: Message"
}
```