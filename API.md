# 각 계층 별 API 형태

```mermaid
graph TD;
    Manager["Presentation (Manager.py)"] --> manage["Business (manage.py)"]; 
    manage --> Persistence["Persistence"]; 
    Persistence --> Database["Database"];
```

## Presentation Layer
### Request
- ...
### Response
- Success Response Body
```py
{
    "status": f"{StatusCode}",
    "msg": f"{성공 메시지}",
    "error": None,
    "data": {
        "data1": "value1",
        "data2": "value2"
    }
}
```

- Error Response Body
```py
{
    "status": f"{StatusCode}",
    "msg": f"{실패 메시지}",
    "error": {
        "code": f"{StatusCode}{f'{번호}'.zfill(4)}",
        "ex": ex
    },
    "data": None
}
```
## Business Layer
### Request
- ...
### Response
- Success Response Body


- Error Response Body

## Persistence Layer
### Request
- ...
### Response
- Success Response Body


- Error Response Body