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
# Stage 2 
### Database Design
# Database Choice

Uses PostgreSQL (Relational Database) because:

Structured data
Strong relationships
ACID properties
Efficient querying using indexes
# Schema Design
### Students Table
CREATE TABLE students (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100) UNIQUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
# Notification Table
CREATE TABLE notifications (
    id INT PRIMARY KEY AUTO_INCREMENT,
    student_id INT,
    title VARCHAR(255),
    message TEXT,
    type VARCHAR(50),
    is_read BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (student_id) REFERENCES students(id)
);
### Indexing
CREATE INDEX idx_notifications_student
ON notifications(student_id, is_read, created_at DESC);
### Mapping with APIs
## Get Notifications
SELECT *
FROM notifications
WHERE student_id = 1042 AND is_read = false
ORDER BY created_at DESC;
### Create Notification
INSERT INTO notifications (student_id, title, message, type)
VALUES (1042, 'Results Published', 'Semester results released', 'result');
### Mark as Read
UPDATE notifications
SET is_read = true
WHERE id = 1;
### Delete Notification
DELETE FROM notifications
WHERE id = 1;

### Scaling Problems
-Slow queries with large data
-Storage growth
-High DB load
-Write bottlenecks
### Solutions
Indexing
Pagination
Caching (Redis)
Partitioning
Archiving old data
Queue-based processing
# Stage 3 - Query Optimization
### Problem
SELECT *
FROM notifications
WHERE student_id = 1042 AND isRead = false
ORDER BY createdAt DESC;
### Issues
Full table scan
Sorting overhead
Slow at scale
### Solution Composite Index
CREATE INDEX idx_opt
ON notifications(student_id, is_read, created_at DESC);
### Improved Performance
Direct index lookup
No full scan
Faster sorting
# Stage 4 - Performance & Scaling
### Problems
DB overload
repeated API calls
slow response time
### Solutions
## Pagination
SELECT *
FROM notifications
WHERE student_id = 1042
ORDER BY created_at DESC
LIMIT 20 OFFSET 0;
## Caching
Store recent notifications in Redis
Reduce DB hits
## WebSocket
Real-time push instead of polling
## Read Replica
Separate read/write DB load
# Stage 5 - Bulk Notification System
Problem

Sending notifications to 50,000 students is slow.

## Bad Approach
Loop → DB insert → Email → Push
## Good Approach (Queue Based)
## Architecture
Admin → Queue → Workers → DB + Email + Push
## Batch Processing
Process 1000 users at a time
Async execution
## Worker Logic
Fetch batch
Insert notifications
Send email
Push notification
## Benefits
Scalable
Fast
Non-blocking
Reliable delivery
## Stage 6 - Priority Inbox System 
### Approach Used
Implemented a real-time ranking system using:
 Min Heap (PriorityQueue in Java)  
 Custom priority score calculation  
 API-based notification fetching 
### Priority Formula
Priority = Weight(Type) + Recency(Timestamp)
### Data Structure Used
PriorityQueue

<img width="1754" height="1130" alt="image" src="https://github.com/user-attachments/assets/b312d4db-7268-46ef-bec4-2c0bc0df7c79" />
