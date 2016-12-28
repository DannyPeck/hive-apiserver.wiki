# API Documentation
This document will provide the backend apiserver's interface.

### Authentication
All authenticated routes (/v1/...) require the Authorization header.
#### Headers
|      key     |           value            |
|--------------|----------------------------|
| Authorization|  "bearer " + access_token  |

### Users
#### Non Admin Routes
| type   |         route          |     method     | Authenticated |
|--------|------------------------|----------------|---------------|
| GET    | /v1/users/profile      | profile        |     true      |

#### Admin Routes
| type   |         route           | method | Authenticated |
|--------|-------------------------|--------|---------------|
| POST   | /v1/admin/users         | create |     true      |
| GET    | /v1/admin/users         | getAll |     true      |
| GET    | /v1/admin/users/:userId | getOne |     true      |
| PUT    | /v1/admin/users/:userId | update |     true      |
| DELETE | /v1/admin/users/:userId | delete |     true      |

#### Format
GET /v1/users/profile

Response
```JavaScript
{
  "_id": "5814efa0bc7a3a0cab87354f",
  "email": "danieljpeck93@gmail.com",
  "username": "djpeck",
  "job_title": "Software Engineer"
}
```

GET /v1/admin/users

Response
```JavaScript
{
  "users": [
    {
      "_id": "5814efa0bc7a3a0cab87354f",
      "email": "danieljpeck93@gmail.com",
      "username": "djpeck",
      "org_id": "585385c7b3a96a9189c64d11",
      "password": "DennisNedry",
      "job_title": "Software Engineer",
      "role": "user",
      "token": "token"
    }
  ]
}
```
GET /v1/admin/users/:userId

Response
```JavaScript
{
  "user": {
    "_id": "5814efa0bc7a3a0cab87354f",
    "email": "danieljpeck93@gmail.com",
    "username": "djpeck",
    "org_id": "585385c7b3a96a9189c64d11",
    "password": "DennisNedry",
    "job_title": "Software Engineer",
    "role": "user",
    "token": "token"
  }
}
```
POST /v1/admin/users
```JavaScript
{
   "user": {
      "email" : "danieljpeck93@gmail.com",
      "username": "djpeck",
      "password": "DennisNedry",
      "job_title": "Software Engineer",
      "role": "user"
   }
}
```
Response
```JavaScript
{
  "user": {
    "_id": "5814efa0bc7a3a0cab87354f",
    "org_id": "585385c7b3a96a9189c64d11",
    "email": "danieljpeck93@gmail.com",
    "username": "djpeck",
    "password": "DennisNedry",
    "job_title": "Software Engineer",
    "role": "user"
  }
}
```
PUT /v1/admin/users/:userId

```JavaScript
{
   "user": {
      "job_title": "Project Manager"
   }
}
```
Response
```JavaScript
{
  "user": {
    "_id": "5814efa0bc7a3a0cab87354f",
    "org_id": "585385c7b3a96a9189c64d11",
    "email": "danieljpeck93@gmail.com",
    "username": "djpeck",
    "password": "DennisNedry",
    "job_title": "Project Manager"
    "role": "user",
    "token": "token"
  }
}
```

DELETE /v1/admin/users/:userId

Response

true or false

### Login
#### Non Admin Routes

| type   |     route         | method | Authenticated |
|--------|-------------------|--------|---------------|
| POST   | /login            | login  |     false     |

#### Admin Routes

| type   |     route         | method | Authenticated |
|--------|-------------------|--------|---------------|
| POST   | /admin/login      | login  |     false     |

#### Format
POST /login
```JavaScript
{
	"email": "danieljpeck93@gmail.com",
	"password": "DenisNedry"
}
```
Response
```JavaScript
{
  "token": "token"
}
```
POST /admin/login
```JavaScript
{
  "email": "djpeck",
  "password": "DenisNedry"
}
```
Response
```JavaScript
{
  "token": "token"
}
```

### Organizations
#### Non Admin Routes
| type   |               route      |    method     | Authenticated |
|--------|--------------------------|---------------|---------------|
| GET    | /v1/organizations        | getAll        |     true      |
| GET    | /v1/organizations/:orgId | getOne        |     true      |
| PUT    | /v1/organizations/:orgId | update        |     true      |

#### Admin Routes
| type   |              route             | method | Authenticated |
|--------|--------------------------------|--------|---------------|
| POST   | /v1/admin/organizations        | create |     true      |
| GET    | /v1/admin/organizations        | getAll |     true      |
| GET    | /v1/admin/organizations/:orgId | getOne |     true      |
| PUT    | /v1/admin/organizations/:orgId | update |     true      |
| DELETE | /v1/admin/organizations/:orgId | delete |     true      |

#### Format
GET /v1/organizations

Response
```JavaScript
{
  "organizations": [
    {
      "_id": "5814efa0bc7a3a0cab87354f",
      "name": "test-org",
      "location": "Indianapolis, IN",
      "website": "www.test-org.org",
      "industry": "testing"
    }
  ]
}
```
GET /v1/organizations/:orgId

Response
```JavaScript
{
  "organization": {
     "_id": "5814efa0bc7a3a0cab87354f",
     "name": "test-org",
     "location": "Indianapolis, IN",
     "website": "www.test-org.org",
     "industry": "testing"
  }
}
```
PUT /v1/organizations/:orgId

```JavaScript
{
   "organization": {
     "name": "test-org",
     "location": "Indianapolis, IN",
     "website": "www.test-org.org",
     "industry": "testing"
   }
}
```
Response
```JavaScript
{
   "organization": {
     "_id": "5814efa0bc7a3a0cab87354f",
     "name": "test-org",
     "location": "Indianapolis, IN",
     "website": "www.test-org.org",
     "industry": "testing"
   }
}
```

POST /v1/admin/organizations
```JavaScript
{
   "organization": {
     "name": "test-org",
     "location": "Indianapolis, IN",
     "website": "www.test-org.org",
     "industry": "testing"
   }
}
```
Response
```JavaScript
{
   "organization": {
     "_id": "5814efa0bc7a3a0cab87354f",
     "name": "test-org",
     "location": "Indianapolis, IN",
     "website": "www.test-org.org",
     "industry": "testing"
   }
}
```

DELETE /v1/admin/organizations/:orgId

Response

true or false

### Messages
#### Routes
| type   |          route          | method | Authenticated |
|--------|-------------------------|--------|---------------|
| POST   | /v1/messages            | create |     true      |
| GET    | /v1/messages            | getAll |     true      |
| GET    | /v1/messages/:messageId | getOne |     true      |
| PUT    | /v1/messages/:messageId | update |     true      |
| DELETE | /v1/messages/:messageId | delete |     true      |

Important query parameter examples:
- GET /v1/messages?sender=username
- GET /v1/messages?receiver=username
- GET /v1/messages?org_id=org_id
