**URL**: chat/api/\<VERSION\>

## Schemas

### Room

```
id: { type: String },
name: { type: String, default: 'New group' },
description: { type: String },
participants: [
  id: { type: String },
  role: { type: Number }
],
createdAt: { type: Date },
updatedAt: { type: Date } 
```

#### Endpoints
- GET /rooms
- GET /rooms/:id
- GET /rooms/:id/messages
- POST /rooms
- PATCH /rooms/:id/info
- PATCH /rooms/:id/participants
- DELETE /rooms/:id

### Message

```
id: { type: String },
userId: { type: String },
roomId: { type: String },
text: { type: String },
replyTo: { type: String }, 
reports: [
  {
    id: { type: String },
    userId: { type: String },
    madeAt: { type: Date }
  }
],
createdAt: { type: Date },
updatedAt: { type: Date } 
```

#### Endpoints
- GET /messages
- POST /messages
- PATCH /messages/:id
- PATCH /messages/:id/report