# API Documentation

Welcome to the API documentation for our project. Here you will find detailed information about the available API endpoints, including request methods, required parameters, and sample responses.

## Base URL

All API requests should be made to the base URL: `https://localhost:3000/api`

## Endpoints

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
            "name": "Another Project",
            "description": "This is another new project",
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

### Get all projects

Gets all projects.

#### HTTP Request

`GET /project`

#### Success Response

- **Code**: 201 Created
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

### Get project by ID

Gets a project with the given id.

#### HTTP Request

`GET /project`

#### URL Parameters

- `id` (string): Required. ID of the project.

Example request URL: `/api/stream/65f32ad2e19567a422d6f135`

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

### Delete Project

Deletes a project with the given id.

#### HTTP Request

`DEL /project`

#### URL Parameters

- `id` (string): Required. ID of the project.

Example request URL: `/api/stream/65f32ad2e19567a422d6f135`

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