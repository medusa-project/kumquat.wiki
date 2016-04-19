For endpoints that require authentication/authorization, you must be on a campus IP address, and you will need to authenticate using HTTP Basic--contact @adolski for more information.

# Collections

## List

`GET /collections`

* Auth required?: No
* Response content types: `text/html`, `application/json`

## View

`GET /collections/:id`

* Auth required?: No
* Response content types: `text/html`, `application/json`

# Items

## List

`GET /items`

* Auth required?: No
* Response content types: `text/html`, `application/json`

## View

`GET /items/:id`

* Auth required?: No
* Response content types:
    * `text/html`
    * `application/json`
    * `application/xml` (DLS XML; auth required; pass a `version` query variable to get a representation that conforms to a particular schema version)

## Create/Update

`POST /items`

Posted items will be either created or updated according to their `repositoryId`.

* Auth required?: Yes
* Request content types: `application/xml` ([DLS XML](https://github.com/medusa-project/PearTree/blob/develop/public/schema) conforming to one of the available schema versions)
* Response content types: `text/plain`

### Query Parameters

| Name    | Description    | Type    | Required? | Allowed Values |
| ------- | -------------- | ------- | --------- | -------------- |
| version | Schema version | Integer | Yes       | 1, 2           |

## Delete

`DELETE /items/:id`

* Auth required?: Yes
* Request content types: any
* Response content types: `text/plain`
