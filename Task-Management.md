## Get Tasks
Get all existing tasks for a user

### Route
```
GET /api/tasks
```
### Authentication
Requires JWT token in request header

### Request

```
const res = await fetch('http://localhost:5050/api/tasks',{
    method: 'GET',
    headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${token}` 
    }
});
```

### Response

On failure: 
| Parameter  | Description |
| ------------- | ------------- |
| message  | to indicate failure reason |

On success, returns array of all tasks:
| Parameter  | Type |Description |
| ------------- | ----| ------------- |
| _id  | ObjectId | unique task id |
| title  | String | task title |
| description | String | (optional) task description |
| completion | Boolean | indicates completion status |
| due_date  | Date | task due date |
| user_id  | ObjectId | ID of user who created task |

## Create New Task
Create a new task with a title

### Route
```
POST /api/tasks
```
### Authentication
Requires JWT token in request header

### Request

In request body:
| Parameter  | Description |
| ------------- | ------------- |
| title  | task title |
| completed  | completion status (default false) |

```
const res = await fetch('/api/tasks',{
    method: 'POST',
    headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${token}` 
    },
    body: JSON.stringify({title:title,completed:false})
});
```

### Response

On failure: 
| Parameter  | Description |
| ------------- | ------------- |
| message  | to indicate failure reason |

On success, returns the new task:
| Parameter  | Type |Description |
| ------------- | ----| ------------- |
| _id  | ObjectId | unique task id |
| title  | String | task title |
| description | String | task description (default empty) |
| completion | Boolean | completion status |
| due_date  | Date | due date (default null) |
| user_id  | ObjectId | ID of user |


## Update a Task
Update task title, description and/or due date

### Route
```
PUT /api/tasks/:id
```
### Authentication
Requires JWT token in request header

### Request

In request body:
| Parameter  | Description |
| ------------- | ------------- |
| title  | updated title |
| description  | updated description |
| due_date  | updated due date |

```
const res = await fetch(`/api/tasks/${task_id}`,{
    method: 'PUT',
    headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${token}` 
    },
    body: JSON.stringify({title:newTitle,description:newDescription,due_date:newDate})               
});
```

### Response

| Parameter  | Description |
| ------------- | ------------- |
| message  | to indicate success/failure |


## Delete a Task
Delete an existing task

### Route
```
DELETE /api/tasks/:id
```
### Authentication
Requires JWT token in request header

### Request

```
const res = await fetch(`/api/tasks/${task_id}`,{
    method: 'DELETE',
    headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${token}` 
    }
});
```

### Response

| Parameter  | Description |
| ------------- | ------------- |
| message  | to indicate success/failure |


## Toggle Task Completion Status
Toggle an existing task to mark it as completed/uncompleted

### Route
```
PATCH /api/tasks/:id/toggle 
```
### Authentication
Requires JWT token in request header

### Request

```
const res = await fetch(`/api/tasks/${task_id}/toggle`,{
    method: 'PATCH',
    headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${token}` 
    }
});
```

### Response

| Parameter  | Description |
| ------------- | ------------- |
| message  | to indicate success/failure |
