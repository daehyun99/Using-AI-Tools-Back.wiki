## Layered Architechure
```mermaid
graph TD;
    Manager["Presentation (Manager.py)"] <--> manage["Business (manage.py)"]; 
    manage <--> Persistence["Persistence"]; 
    Persistence <--> Database["Database"];
```

## Presentation Layer
### Request
- ...
```py
{
    None
}
```

### Response
- Success Response Body
```py
{
    None
}
```

- Error Response Body
```py
{
    None
}
```

## Business Layer
### Request
- ...
```py
{
    None
}
```

### Response
- Success Response Body
```py
{
    "status": f"{StatusCode}",
    "msg": "✅ Response Success",
    "error": None,
    "data": {
        "data1": "value1",
        "data2": "value2",
        ...
        "dataN": "valueN"
    }
}
```

- Error Response Body
```py
{
    "status": f"{StatusCode}",
    "msg": "🛑 ErrorResponse",
    "error": {
        "code": f"{StatusCode}{Service}{DetailCode}",
        "ex": ex
    },
    "data": None
}
```
## Persistence Layer
### Request
- ...
```py
{
    None
}
```

### Response
- Success Response Body
```py
{
    None
}
```

- Error Response Body
```py
{
    None
}
```