# Design

#RESTful API

The Cats Galore RESTful API offers a handful of calls to get information on Breeds, Adoptables, and Adoption Organizations. There are three main models which are returned in JSON format. These include Breed, Adoptable, and Organization. Each follows the same format and will include the same attributes, if no information was available then the field will be "N/A".

## Apiary

The initial mock-up of the API was performed in Apiary using API Blueprint. This gives a mock way to make calls to the api in order to test out the api without actual implementation.

Plenty of information can be found [here](https://apiary.io/how-it-works) and [here](https://apiblueprint.org/documentation/tutorial.html) on the use of Apiary and API Blueprint.

Here is the [Cats Galore Apiary API](http://docs.catsgalore1.apiary.io/#reference).

## Flask and SQLAlchemy

The two main tools used to create the the API for CatsGalore were Flask and SQLAlchemy. Models were build in SQLAlchemy. Then Flask was used to create routes with attached functions which processed data. An example is provided below.

@app.route('/api/example', methods = ['GET'])
def example_api():
    # Do some work here to get the data from the database
    # Put that info into a dict d
    return jsonify(d)

This will return the results in JSON format so they can be easily used by the caller. Note that paging/pagination is also available when needed. The default values are set to default page of 0 and the page size is 5. If it is available it is appended in one of the following ways:
* yoururl/api/example (page is 0, page_size is 5)
* yoururl/api/example?page=1 (page is 1, page_size is 5)
* yoururl/api/example?page_size=10 (page is 0, page_size is 10)
* yoururl/api/example?page=1&page_size=10 (page is 1, page_size is 10)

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
{  
   "breeds":[  
      {  
         "description":"Medium sized and muscular cat with a ticked coat and the general appearance of a mountain lionCoat appears iridescent due to its agouti ticking, with bands of color on each hairAlso exists in a Somali variety, which has a  longer coat and furnishings on its ears and tailLarge eyes are surrounded by dark \"eyeliner\" and then another ring of lighter color ",
         "grooming":"",
         "hairLength":"medium  |  short",
         "id":1,
         "images":[  
            "http://en.wikipedia.org/wiki/File:Gustav_chocolate.jpg "
         ],
         "name":"Abyssinian",
         "origin":"Egypt",
         "personality":"active  |  affectionate  |  agenda-driven  |  busy  |  curious  |  intelligent  |  interactive  |  loyal  |  playful  |  social ",
         "recognitions":"N/A",
         "shedding":"",
         "size":"medium",
         "types":"natural",
         "weight":"(7.5 to 16) lb  (pounds)",
         "wikiLink":"http://en.wikipedia.org/wiki/Abyssinian_(cat)"
      },
      {  
         "description":"Large cat with an undomesticated appearance and a naturally short tailTail is generally does not reach its hock, but is at least an inch longCoat may be short and plush or medium longWell muscled with solid bone structureGait, gaze, and size lend to its wild look ",
         "grooming":"minimal",
         "hairLength":"long  |  medium  |  short",
         "id":2,
         "images":[  
            "http://www.a-kitty-cats-life.com/american-bobtail.html "
         ],
         "name":"American Bobtail",
         "origin":"United States",
         "personality":"active  |  affectionate  |  intelligent ",
         "recognitions":"N/A",
         "shedding":"",
         "size":"large",
         "types":"crossbreed",
         "weight":"(7 to 15) lb  (pounds)",
         "wikiLink":"http://en.wikipedia.org/wiki/American_Bobtail"
      },
      {  
         "description":"Medium sized cat with ears that curl out and back into a rosebud positionBorn with straight ears which start to curl back when they are a few days old and finish at about 16 weeksEyes are large and round in shapeCoat may be long or short, and is silky in texture with minimal shedding ",
         "grooming":"minimal",
         "hairLength":"long  |  short",
         "id":3,
         "images":[  
            "http://www.catsinfo.com/amcurl.html "
         ],
         "name":"American Curl",
         "origin":"United States",
         "personality":"affectionate  |  curious  |  energetic  |  inquisitive  |  intelligent  |  social ",
         "recognitions":"N/A",
         "shedding":"minimal",
         "size":"medium",
         "types":"mutation",
         "weight":"(6.8 to 11) lb  (pounds)",
         "wikiLink":"http://en.wikipedia.org/wiki/American_Curl"
      },
      {  
         "description":"Considered medium in size, proportions, musculature, and boningCoat is short, hard, smooth, dense, and requires almost no groomingAdapts to a wide range of living situationsMatures fully at around three or four years of age ",
         "grooming":"moderate",
         "hairLength":"short",
         "id":4,
         "images":[  
            "http://www.assetsoflife.com/The-Cat-Place/American_Shorthair_Cat.htm "
         ],
         "name":"American Shorthair",
         "origin":"United States",
         "personality":"active  |  curious  |  gentle  |  intelligent  |  playful  |  tolerant ",
         "recognitions":"N/A",
         "shedding":"minimal",
         "size":"medium  |  large",
         "types":"mutation",
         "weight":"(8 to 15) lb  (pounds)",
         "wikiLink":"http://en.wikipedia.org/wiki/American_Shorthair"
      },
      {  
         "description":"Medium sized and proportioned cat which has a wiry coatCoat is springy and may be spiked or curly, with the hairs being hooked, crimped, or bentMay require bathing, as it may have sensitive or oily skinReaches full maturity at around age three or four ",
         "grooming":"minimal",
         "hairLength":"short",
         "id":5,
         "images":[  
            "http://www.catfacts.org/american-wirehair-cat-facts.htm "
         ],
         "name":"American Wirehair",
         "origin":"United States",
         "personality":"active  |  affectionate  |  calm  |  gentle  |  inquisitive  |  intelligent  |  loyal  |  playful  |  tolerant ",
         "recognitions":"N/A",
         "shedding":"minimal",
         "size":"medium  |  large",
         "types":"natural",
         "weight":"(7.9 to 15) lb  (pounds)",
         "wikiLink":"http://en.wikipedia.org/wiki/American_Wirehair"
      }
   ]
}
```

### Breed
GET API call to get information for a single breed based on ID.

`GET http://catsgalore.apiblueprint.org/api/breeds/{breed_id}`

Response when valid returns successfully

`200`

``Response format

`(application/json)`

```javascript
{
     "id": 2345,
     "breed": "Abyssinian",
     "type": "natural",
     "size": "medium",
     "weight": "(7.5 to 16)lb (pounds)",
     "personality": ["active",
                     "affectionate",
                     "agenda-driven",
                     "busy",
                     "curious",
                     "intelligent",
                     "interactive",
                     "loyal",
                     "playful",
                     "social"],
     "hair_length": ["medium",
                     "short"],
     "origin": "Egypt",
     "description": ["Medium-sized and muscular cat with a ticked coat and the general appearance of a mountain lion",
                     "Coat appears iridescent due to its agouti ticking, with bands of color on each hair", "Also exists in a Somali variety, which has a  longer coat and furnishings on its ears and tail",
                     "Large eyes are surrounded by dark &quot;eyeliner&quot; and then another ring of lighter color"],
     "temperament": ["active",
                     "affectionate",
                     "agenda-driven",
                     "busy",
                     "curious", 
                     "intelligent", 
                     "interactive", 
                     "loyal", 
                     "playful", 
                     "social"],
     "history": ["Developed in Egypt in the mid-19th century, despite the reference in the breed&apos;s name to Ethiopia, and ay descend from cats depicted in ancient Egyptian art", 
                 "Further developed in Great Britain after being brought by soldiers", 
                 "Known in the United States since first being shown there in 1909, and grew in popularity during the 1930s"],
     "recognitions": ["The Cat Fanciers&apos; Association, Inc.  (CFA)", 
                      "The International Cat Association  (TICA)", 
                      "The Governing Council of the Cat Fancy  (GCCF)", 
                      "Fédération Internationale Féline  (FIFe)"],
     "wiki_link": "http://en.wikipedia.org/wiki/Abyssinian_(cat)",
     "images": ["http://images6.fanpop.com/image/photos/33400000/Cute-Cats-cats-33440930-1280-800.jpg"]

    }
```

## Adoptables

Following are the API calls that pertain to Adoptables

### List All Adoptables

GET API call to get a list of all Adoptables with paging. The default page is 0 and page size is 5.

`GET http://catsgalore.apiblueprint.org/api/adoptables?page=0&page_size=5`

Response when valid returns successfully

`200`

``Response format

`(application/json)`

```javascript
[
    {
        "id": 45678,
        "org_id": 7890,
        "name": "marcos",
        "breed": "siamese",
        "breed_id" : 1985,
        "mixed": "No",
        "age": "Baby",
        "sex": "Male",
        "weight": "5 pounds",
        "images": ["http://images6.fanpop.com/image/photos/33400000/Cute-Cats-cats-33440930-1280-800.jpg"]
   },
   ...
]
```

### Adoptable

GET API call to get an adoptables information based on ID.

`GET http://catsgalore.apiblueprint.org/api/adoptables/{adoprable_id}`

Response when valid returns successfully

`200`

``Response format

`(application/json)`

```javascript
{
     "id": 45678,
     "org_id": 7890,
     "name": "marcos",
     "breed": "siamese",
     "breed_id" : 1985,
     "mixed": "No",
     "age": "Baby",
     "sex": "Male",
     "weight": "5 pounds",
     "images": ["http://images6.fanpop.com/image/photos/33400000/Cute-Cats-cats-33440930-1280-800.jpg"]
}
```

### List All Adoptables By Breed

GET API call to get a list of all Adoptables by Breed with paging. The default page is 0 and page size is 5. There is no default Breed.

`GET http://catsgalore.apiblueprint.org/api/adoptables/breed/{breed_id}?page=0&page_size=5`

Response when valid returns successfully

`200`

``Response format

`(application/json)`

```javascript
[
    {
        "id": 45678,
        "org_id": 7890,
        "name": "marcos",
        "breed": "siamese",
        "breed_id" : 1985,
        "mixed": "No",
        "age": "Baby",
        "sex": "Male",
        "weight": "5 pounds",
        "images": ["http://images6.fanpop.com/image/photos/33400000/Cute-Cats-cats-33440930-1280-800.jpg"]
   },
   ...
]
```

### List All Adoptables By Organization

GET API call to get a list of all Adoptables by Organization with paging. The default page is 0 and page size is 5. There is no default organization.

`GET http://catsgalore.apiblueprint.org/api/adoptables/organization/{organization_id}?page=0&page_size=5`

Response when valid returns successfully

`200`

``Response format

`(application/json)`

```javascript
[
    {
        "id": 45678,
        "org_id": 7890,
        "name": "marcos",
        "breed": "siamese",
        "breed_id" : 1985,
        "mixed": "No",
        "age": "Baby",
        "sex": "Male",
        "weight": "5 pounds",
        "images": ["http://images6.fanpop.com/image/photos/33400000/Cute-Cats-cats-33440930-1280-800.jpg"]
   },
   ...
]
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
[
    {
        "id": 45678,
        "name": "Catastic",
        "address1": "123 Cat Lane",
        "address2": "",
        "city": "Seattle",
        "state": "Washington",
        "zip": "98101",
        "country": "United States",
        "latitude": 47.6,
        "longitude": 122.33,
        "phone": "(281) 330-8004",
        "fax": "(281) 373-9384",
        "email": "cutecats@catastic.com"
    }
]
```

### Organization

GET API call to get an Organizatioon.

`GET http://catsgalore.apiblueprint.org/api/organizations/{org_id}`

Response when valid returns successfully

`200`

``Response format

`(application/json)`

```javascript
{
    "id": 45678,
    "name": "Catastic",
    "address1": "123 Cat Lane",
    "address2": "",
    "city": "Seattle",
    "state": "Washington",
    "zip": "98101",
    "country": "United States",
    "latitude": 47.6,
    "longitude": 122.33,
    "phone": "(281) 330-8004",
    "fax": "(281) 373-9384",
    "email": "cutecats@catastic.com"
}