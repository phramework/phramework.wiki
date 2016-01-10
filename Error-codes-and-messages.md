phramework relies on exceptions to handle bad requests any any other not anticipated behaviour.

_phramework 1.2.0_

Basic error response object
```json
{
  "errors": [{
    "status"  : 400,
    "title"   : "Error title",
    "details" : "Error description"
  }]
}
```

## NotFoundException
Status code `404`
Used when server has not found anything matching the Request-URI or requested resource. No indication is given of whether the condition is temporary or permanent.

Examples:
```json
{
  "errors": [
    {
      "status": 404,
      "detail": "Method not found",
      "title": "Method not found"
    }
  ]
}
```
## RequestException
Status code `400`
## PermissionException
Status code `403`
## ForbiddenException
Status code `403`
## UnauthorizedException
Status code `401`
## MissingParametersException
Status code `422`
```json
{
  "errors": [
    {
      "status": 422,
      "detail": "Missing parameters",
      "title" : "Missing parameters",
      "meta" : {
        "missing": ["name", "last_name"]
      }
    }
  ]
}
```
## IncorrectParametersException
Status code `422`
### 1
```json
{
  "errors": [
    {
      "status": 422,
      "detail": "Incorrect parameters",
      "title" : "Incorrect parameters",
      "meta" : {
        "incorrect": [
        {
            "type": "object",
            "failure": "properties",
            "properties": {
              "first_name": [
                {
                  "type": "string",
                  "failure": "type"
                }
              ],
              "birth_date": [
                {
                  "type": "date",
                  "failure": "format"
                }
              ]
            }
          }
        ]
      }
    }
  ]
}
```
### 2
#### Request
```json
{
    "data":{
        "type": "user_data",
        "attributes" : {
            "value": "XX432423"
        }
    }
}
```
#### Response
```json
{
  "errors": [
    {
      "status": 422,
      "detail": "Incorrect parameters",
      "title" : "Incorrect parameters",
      "meta" : {
        "incorrect": [{
            "type": "integer",
            "failure": "type"            
        }]
      }
    }
  ]
}
```
### 3
#### Validation model
```json
{
  "type": "object",
  "properties": {
    "data": {
      "type": "object",
      "properties": {
        "attributes": {
          "type": "object",
          "properties": {
            "my_int": {
              "type": "integer"
            },
          },
          "required": ["my_int"]
        }
      },
      "required": ["attributes"]
    }
  },
  "required": ["data"]
}
```
#### Response
```json
{
  "errors": [{
    "status": 422,
    "detail": "Incorrect parameters",
    "title": "Incorrect parameters",
    "meta": {
      "incorrect": [{
        "type": "object",
        "failure": "properties",
        "properties": {
          "data": [{
            "type": "object",
            "failure": "properties",
            "properties": {
              "attributes": [{
                "type": "object",
                "failure": "properties",
                "properties": {
                  "my_int": [{
                    "type": "integer",
                    "failure": "type"
                  }]
                }
              }]
            }
          }]
        }
      }]
    }
  }]
}
```
## MethodNotAllowedException
Status code `405`
```json
Allowed: DELETE, PUT

{
  "errors": [
    {
      "status": 422,
      "detail": "Incorrect parameters",
      "title" : "Incorrect parameters",
      "meta" : {
        "allowed": ["DELETE", "PUT"]
      }
    }
  ]
}
```
## ServerException
Status code `500`
## NotImplementedException
Status code `501`
## Exception
Status code `400`