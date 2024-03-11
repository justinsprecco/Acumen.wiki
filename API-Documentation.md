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