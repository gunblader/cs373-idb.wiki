# PostgreSQL Database
We used these two APIs to gather information that we put into our database.
 - Pet Finder API
 - Wolfram Alpha API

The files responsible for creating and populating the database are:
- pythonwebapp/
  - app
    * api_calls.py
    * make_db.py
    * models.py

api_calls.py holds the functions that call out to the APIs and returns the responses.
models.py holds the schema of the database. This includes the tables, their attributes and the config to connect to the database in truth. We are using flask-sqlalchemy to abstract and manipulate the data.
make_db.py does all the logic of parsing the responses from the api calls and makes it conform to that models we are using. It then sends all the parsed and formatted data to the database.

From the samples below you can see that the format, of the response received from Pet Finder is JSON and XML from Wolfram Alpha. JSON is pretty easy to handle. I was able to grab all the data from the JSON response by treating it like a python Dictionary. However, to parse the XML, I had to make a custom parser in make_db.py which knows how to look at elements and its attributes.

### Wolfram Alpha API
The Wolfram|Alpha Webservice API provides a web-based API allowing the computational and presentation capabilities of Wolfram|Alpha to be integrated into web, mobile, desktop, and enterprise applications.

The API allows clients to submit free-form queries similar to the queries one might enter at the Wolfram|Alpha website, and for the computed results to be returned in a variety of formats. The API is implemented in a standard REST protocol using HTTP GET requests. Each result is returned as a descriptive XML structure wrapping the requested content format.

OUTPUT (WOLFRAM|ALPHA)
To understand the workings of the API, it is necessary to know some details about Wolfram|Alpha output. The output is divided into rectangular regions called pods, each of which corresponds roughly to one category of result. Each pod has a title ("Input interpretation" is the title of the first pod) and content, which is sometimes further divided into subpods. 

Sample query:
```
"http://api.wolframalpha.com/v2/query?input=pi&appid=XXXX&input=manx(cat%20breeds)&format=plaintext"
```

Sample Output:
```
<?xml version='1.0' encoding='UTF-8'?>
<queryresult success='true'error='false'numpods='10'datatypes='CatBreed,Country,WikipediaStats'timedout=''timedoutpods=''timing='2.815'parsetiming='0.23'parsetimedout='false'recalculate=''id='MSPa2701fda21159af841h2000019dc1eb6c36h169d'host='http://www3.wolframalpha.com'server='10'related='http://www3.wolframalpha.com/api/v2/relatedQueries.jsp?id=MSPa2711fda21159af841h2000064cec75168b28a4h&s=10'version='2.6'profile='EnterDoQuery:0.,StartWrap:2.81466'>
 <pod title='Input interpretation' scanner='Identity' id='Input' position='100' error='false' numsubpods='1'>
  <subpod title=''>
   <plaintext>Manx  (cat breed)</plaintext>
  </subpod>
 </pod>
 <pod title='Alternate names' scanner='Data' id='AlternateNames:CatBreedData' position='200' error='false' numsubpods='1'>
  <subpod title=''>
   <plaintext>Manks  |  Rumpy  |  Stubbin</plaintext>
  </subpod>
 </pod>
 <pod title='Image' scanner='Data' id='Image:CatBreedData' position='300' error='false' numsubpods='1'>
  <subpod title=''>
   <imagesource>http://www.catencylopedia.com/MANXCAT.htm</imagesource>
   <plaintext></plaintext>
  </subpod>
 </pod>
 <pod title='Properties' scanner='Data' id='Properties:CatBreedData' position='400' error='false' numsubpods='1'>
  <subpod title=''>
   <plaintext>type of breed | mutation size | medium weight | (7.7 to 12) lb  (pounds) hair length | long  |  medium  |  short shedding | minimal grooming | minimal origin | Isle of Man</plaintext>
  </subpod>
  <states count='1'>
   <state name='Show metric'   input='Properties:CatBreedData__Show metric' />
  </states>
 </pod>
 <pod title='Description' scanner='Data' id='Description:CatBreedData' position='500' error='false' numsubpods='1'>
  <subpod title=''>
   <plaintext>Round cat that is often born tailless Fur is short and dense, with harder guard hairs that give a glossy look Tail can be entirely missing to normal length Long hind legs give it a hopping gait</plaintext>
  </subpod>
 </pod>
 ....
 ....
 ....
</queryresult>
```


### Pet Finder API
The Petfinder API gives developers access to access Petfinder's database of over 300,000 adoptable pets and 11,000 animal welfare organizations (AWO). In addition to searching for adoptable pets on the Petfinder.com web site, you can use the API to create your own dynamic pet web sites or applications, using the same data we use on Petfinder.com.


Sample query:
```
"http://api.petfinder.com/pet.get?key=XXXXXXX&id=18620461&format=json"
```

Sample Output:
```
{"@encoding":"iso-8859-1",
"@version":"1.0",
"petfinder":{"pet":{"options":{"option":[{"$t":"hasShots"},{"$t":"altered"},{"$t":"housetrained"}]},
"status":{"$t":"A"},
"contact":{"phone":{"$t":"512-354-7875  "},"state":{"$t":"TX"},"address2":{},"email":{"$t":"loveasiamese@yahoo.com"},"city":{"$t":"Austin"},"zip":{"$t":"78711"},"fax":{"$t":"512-861-2342"},"address1":{"$t":"P.O. Box 13474"}},
"age":{"$t":"Adult"},
"size":{"$t":"M"},
"media":{"photos":{"photo":[{"@size":"pnt","$t":"http://photos.petfinder.com/photos/pets/18620461/1/?bust=1303698822&width=60&-pnt.jpg","@id":"1"},{"@size":"fpm","$t":"http://photos.petfinder.com/photos/pets/18620461/1/?bust=1303698822&width=95&-fpm.jpg","@id":"1"},{"@size":"x","$t":"http://photos.petfinder.com/photos/pets/18620461/1/?bust=1303698822&width=500&-x.jpg","@id":"1"},{"@size":"pn","$t":"http://photos.petfinder.com/photos/pets/18620461/1/?bust=1303698822&width=300&-pn.jpg","@id":"1"},{"@size":"t","$t":"http://photos.petfinder.com/photos/pets/18620461/1/?bust=1303698822&width=50&-t.jpg","@id":"1"},{"@size":"pnt","$t":"http://photos.petfinder.com/photos/pets/18620461/2/?bust=1303698822&width=60&-pnt.jpg","@id":"2"},{"@size":"fpm","$t":"http://photos.petfinder.com/photos/pets/18620461/2/?bust=1303698822&width=95&-fpm.jpg","@id":"2"},{"@size":"x","$t":"http://photos.petfinder.com/photos/pets/18620461/2/?bust=1303698822&width=500&-x.jpg","@id":"2"},{"@size":"pn","$t":"http://photos.petfinder.com/photos/pets/18620461/2/?bust=1303698822&width=300&-pn.jpg","@id":"2"},{"@size":"t","$t":"http://photos.petfinder.com/photos/pets/18620461/2/?bust=1303698822&width=50&-t.jpg","@id":"2"},{"@size":"pnt","$t":"http://photos.petfinder.com/photos/pets/18620461/3/?bust=1303698822&width=60&-pnt.jpg","@id":"3"},{"@size":"fpm","$t":"http://photos.petfinder.com/photos/pets/18620461/3/?bust=1303698822&width=95&-fpm.jpg","@id":"3"},{"@size":"x","$t":"http://photos.petfinder.com/photos/pets/18620461/3/?bust=1303698822&width=500&-x.jpg","@id":"3"},{"@size":"pn","$t":"http://photos.petfinder.com/photos/pets/18620461/3/?bust=1303698822&width=300&-pn.jpg","@id":"3"},{"@size":"t","$t":"http://photos.petfinder.com/photos/pets/18620461/3/?bust=1303698822&width=50&-t.jpg","@id":"3"}]}},
"id":{"$t":"18620461"},
"shelterPetId":{"$t":"ASR0378"},"breeds":{"breed":[{"$t":"Tabby"},{"$t":"Siamese"}]},"name":{"$t":"Little John II"},"sex":{"$t":"M"},"description":{"$t":"You can fill out an adoption application online on our official website.\n\nPlease contact Dee (tomdee1@austin.rr.com) for more information about this pet.\n\nLittle John is part of a Siamese litter, but he is definately a Tabby all the way. He has beautiful patterns. He is all boy and wants to check everything out. Little John has the biggest eyes and loves to talk to you about your day. He is ready to move into your home."},"mix":{"$t":"yes"},"shelterId":{"$t":"TX1334"},"lastUpdate":{"$t":"2016-02-14T06:29:29Z"},"animal":{"$t":"Cat"}},"@xmlns:xsi":"http://www.w3.org/2001/XMLSchema-instance","header":{"timestamp":{"$t":"2016-04-08T00:04:23Z"},"status":{"message":{},"code":{"$t":"100"}},"version":{"$t":"0.1"}},"@xsi:noNamespaceSchemaLocation":"http://api.petfinder.com/schemas/0.9/petfinder.xsd"}}
```