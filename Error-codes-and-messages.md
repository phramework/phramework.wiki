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
Status code 404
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
Status code 400
## PermissionException
Status code 403
## ForbiddenException
Status code 403
## UnauthorizedException
Status code 401
## MissingParametersException
Status code 422
## IncorrectParametersException
Status code 422
## MethodNotAllowedException
Status code 405
## ServerException
Status code 500
## NotImplementedException
Status code 501
## Exception
Status code 400