For endpoints that require authentication/authorization, you must be on a campus IP address, and you will need to use HTTP Basic authentication--contact @adolski for more information.

# Entities

## Collections

### List

`GET /collections`
* Auth required?: No
* Response content types: `text/html`, `application/json`

### Show

`GET /collections/:id`
* Auth required?: No
* Response content types: `text/html`, `application/json`

## Items

### List

`GET /items`
* Auth required?: No
* Response content types: `text/html`, `application/json`

### Show

`GET /items/:id`
* Auth required?: No
* Response content types: `text/html`, `application/json`

### Create/Update

`POST /items?version=schema_version`
* Auth required?: Yes
* Request content types: `application/xml` ([LRP XML](https://github.com/medusa-project/PearTree/blob/develop/public/schema/1/object.xsd))
* Response content types: `text/plain`
