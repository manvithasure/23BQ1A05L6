# Stage 1

## Notification System REST API Design

### Base URL

```
/api/v1
```

---

## 1. Get All Notifications

### Endpoint

```
GET /api/v1/notifications
```

### Headers

```json
{
  "Authorization": "Bearer <token>"
}
```

### Response

```json
{
  "notifications": [
    {
      "id": 1,
      "title": "Placement Drive",
      "message": "Company interview on Monday",
      "type": "placement",
      "isRead": false
    }
  ]
}
```

---

## 2. Create Notification

### Endpoint

```
POST /api/v1/notifications
```

### Headers

```json
{
  "Authorization": "Bearer <token>",
  "Content-Type": "application/json"
}
```

### Request Body

```json
{
  "title": "Results Published",
  "message": "Semester results released",
  "type": "result"
}
```

### Response

```json
{
  "message": "Notification created successfully"
}
```

---

## 3. Mark Notification as Read

### Endpoint

```
PUT /api/v1/notifications/{id}/read
```

### Response

```json
{
  "message": "Notification marked as read"
}
```

---

## 4. Delete Notification

### Endpoint

```
DELETE /api/v1/notifications/{id}
```

### Response

```json
{
  "message": "Notification deleted successfully"
}
```

---

## Real-Time Notification Design

### Technology

WebSocket

### Flow

1. User logs in.
2. Frontend opens a WebSocket connection.
3. Backend pushes notifications instantly.
4. User receives notifications without refreshing the page.