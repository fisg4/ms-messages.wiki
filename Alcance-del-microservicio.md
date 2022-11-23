**URL**: chat/api/\<VERSION\>

## Schemas

### Room

```
_id: { type: ObjectId },
name: { type: String, default: 'New group' },
description: { type: String },
participants: [
  id: { type: ObjectId },
  role: { type: Number },
  joinedAt: { type: Date },
  leftAt: { type: Date }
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
_id: { type: ObjectId },
userId: { type: ObjectId },
roomId: { type: ObjectId },
text: { type: String },
replyTo: { type: ObjectId }, 
reportedBy: {
  id: { type: String },
  userId: { type: String },
  madeAt: { type: Date }
},
createdAt: { type: Date },
updatedAt: { type: Date } 
```

#### Endpoints
- GET /messages
- POST /messages
- PATCH /messages/:id
- PATCH /messages/:id/report