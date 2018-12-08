## users
```json
{
  "id": {
    "type": "number",
    "increments": true
  },
  "name": {
    "type": "string"
  },
  "email": {
    "type": "string"
  },
  "email_verified_at": {
    "type": "datetime"
  },
  "password": {
    "type": "string"
  },
  "user_role_id": {
    "type": "number"
  },
  "client_id": {
    "type": "string"
  }
}
```

## password_resets
```
{
  "email": {
    "type": "string"
  },
  "token": {
    "type": "string"
  },
  "created_at": {
    "type": "datetime"
  }
}
```