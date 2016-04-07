# Design

#RESTful API

The Cats Galore RESTful API offers a handful of calls to get information on Breeds, Adoptables, and Adoption Organizations. There are three main models which are returned in JSON format. These include Breed, Adoptable, and Organization. Each follows the same format and will include the same attributes, if no information was available then the field will be "N/A".

## Apiary

The initial mock-up of the API was performed in Apiary using API Blueprint. This gives a mock way to make calls to the api in order to test out the api without actual implementation.

Plenty of information can be found [here](https://apiary.io/how-it-works) and [here](https://apiblueprint.org/documentation/tutorial.html) on the use of Apiary and API Blueprint.

Here is the [Cats Galore Apiary API](http://docs.catsgalore1.apiary.io/#reference).

## Flask and SQLAlchemy

The two main tools used to create the API for CatsGalore were Flask and SQLAlchemy. Models were build in SQLAlchemy, and ultimately populated to the database. Then Flask was used to create routes with attached functions which grabs data from the database in the instances of the models. This makes for an effortless way to retrieve rows/data from the database. For each model a to_json() method was written in order to create a dict of the information that is in the instance of the model. This dictionary can then be converted into JSON using jsonify.

An example is provided below.

```python
@app.route('/api/example', methods = ['GET'])
def example_api():
    page = request.args.get('page')
    page_size = request.args.get('page_size')
    if page is None:
        page = 0
    else:
	page = int(page)
    if page_size is None:
	page_size = 5
    else:
	page_size = int(page_size)

    beginning = page*page_size
    results = MyModel.query.limit(page_size).offset(beginning)
    results = update_breeds(convert_to_json(results))
    return jsonify(results=results)
```

This will return the results in JSON format so they can be easily used by the caller. Note that paging/pagination is also available when needed. The default values are set to default page of 0 and the page size is 5. If it is available it is appended in one of the following ways:

```
* yoururl/api/example (page is 0, page_size is 5)
* yoururl/api/example?page=1 (page is 1, page_size is 5)
* yoururl/api/example?page_size=10 (page is 0, page_size is 10)
* yoururl/api/example?page=1&page_size=10 (page is 1, page_size is 10)
````

Because of the structure of the models some work has to be done in a few cases. When getting a(n) adoptable(s) the breed must be retrieved, this is done by looking in the breedAdoptable table, then using the breed_id(s) of that adoptable to look in the breed table, these breeds are then appended to the adoptable (in the dict) before it is returned. A similar process is also done for getting the image links for an adoptable, an adoptable's id is used to look in the adoptableImage table, then this links are appended to the adoptable. When getting a breed a similar process is executed in order to append the images for the breed. 

## Breeds

Following are the API calls that pertain to Breeds

### List All Breeds

GET API call to get a list of all Breeds with paging. The default page is 0 and page size is 5.

`GET http://catsgalore.apiblueprint.org/api/breeds?page=0&page_size=5`

Response when valid returns successfully

`200`

``Response format

`(application/json)`

```javascript

```

### Breed
GET API call to get information for a single breed based on ID.

`GET http://catsgalore.apiblueprint.org/api/breeds/{breed_id}`

Response when valid returns successfully

`200`

``Response format

`(application/json)`

```javascript

```

### List All Adoptables By Breed

GET API call to get a list of all Adoptables by Breed with paging. The default page is 0 and page size is 5. There is no default Breed.

`GET http://catsgalore.apiblueprint.org/api/adoptables/breed/{breed_id}?page=0&page_size=5`

Response when valid returns successfully

`200`

``Response format

`(application/json)`

```javascript

```

### List All Adoptables By Organization

GET API call to get a list of all Adoptables by Organization with paging. The default page is 0 and page size is 5. There is no default organization.

`GET http://catsgalore.apiblueprint.org/api/adoptables/organization/{organization_id}?page=0&page_size=5`

Response when valid returns successfully

`200`

``Response format

`(application/json)`

```javascript

```

## Organizations

Following are the API calls that pertain to Organizations

### List All Organizations

GET API call to get a list of all Organizations with paging. The default page is 0 and page size is 5.

`GET http://catsgalore.apiblueprint.org/api/organizations?page=0&page_size=5`

Response when valid returns successfully

`200`

``Response format

`(application/json)`

```javascript

```

### Organization

GET API call to get an Organizatioon.

`GET http://catsgalore.apiblueprint.org/api/organizations/{org_id}`

Response when valid returns successfully

`200`

``Response format

`(application/json)`

```javascript

```