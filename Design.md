# Design

#RESTful API

## Breeds

### List All Breeds

GET API call to get a list of all Breeds with paging. The default page is 0 and page size is 5.

`GET http://catsgalore.apiblueprint.org/breeds?page=0&page_size=5`

Response when valid returns

 '200'

Response format

'(application/json)'

### Breed