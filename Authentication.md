## User Registration

Signup to use List.ly

### Route
```
POST /api/auth/register
```

### Request

In request body:
| Parameter  | Description |
| ------------- | ------------- |
| username  | signup username |
| password  | signup password |
| email  | signup email |

```
const res = await fetch('/api/auth/register',{
    method:'POST',
    headers: {'Content-Type': 'application/json' },
    body: JSON.stringify({username,password,email})
});
```

### Response

| Parameter  | Description |
| ------------- | ------------- |
| message  | to indicate success/failure  |


## User Login
Login to use List.ly

### Route
```
POST /api/auth/login
```

### Request

In request body:
| Parameter  | Description |
| ------------- | ------------- |
| username  | your username |
| password  | associated password |

```
const res = await fetch('/api/auth/login',{
    method:'POST',
    headers: {'Content-Type': 'application/json' },
    body: JSON.stringify({username,password})
})
```

### Response

On failure:
| Parameter  | Description |
| ------------- | ------------- |
| message  | to indicate failure reason |

On success, returns JWT token:
| Parameter  | Description |
| ------------- | ------------- |
| token | with expiresIn and issuer |

## Get User Profile
View user List.ly profile

### Route
```
GET /api/auth/profile
```
### Authentication
Requires JWT token in request header

### Request

```
const res = await fetch('http://localhost:5050/api/auth/profile',{
    method: 'GET',
    headers:{
        'Authorization': `Bearer ${token}`
    },
});
```

### Response

On failure:
| Parameter  | Description |
| ------------- | ------------- |
| message  | to indicate failure reason |

On success, returns profile:
| Parameter  | Description |
| ------------- | ------------- |
| username  | your username |
| email  | your signup email |