#### User
```
{
    email: {
        type: String,
        required: true,
        unique: true
    },
    password: {
        type: String,
        required: true
    },
    created_at: Date,
    updated_at: Date,
    admin: { type: Boolean, default: false },
    roles: #Array of type role, create new roleSchema
}
```  
