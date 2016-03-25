#Overview

There are 3 main models that back the Cats Galore Database which are Breed, Adoptable, and Organization. 

* A Breed can be connected to any number of Adoptables, and an Adoptable can be connected to any number of Breeds.
* An Organization can be connected to any number of Breeds, and  Breed can be connected to any number of Organizations
* An Adoptable must be connected to one Organization, and an Organization can be connected to any number of Adoptables



#Models
The relationships between the models can be seen below: 
![](https://github.com/gunblader/cs373-idb/blob/master/python-web-app/models.png)

The models were created in python using the SQLAlchemy extension of Flask. You can find more info on these tools [here](http://www.sqlalchemy.org/).
Each model is represented by a class that I wrote as its table representation. In each class, I define the __tablename__ to be its name in our backend Database. I also define variables that correspond with the attributes for that model's database counterpart. The __init__ function is a constructor that takes in the attributes as arguments, this is being done implicitly. The __repr__ method is used to show (print) a representation of an instance of a model. Thinking about the models like tables, each attribute (or class variable) is a column in the table and each instance of the class is a row.

##Breed
**ID:** The ID is the primary key for each unique Breed. It is an integer and cannot be null.

**Name:** The name of the Breed is stored in the name attribute. It is a string and cannot be null.

**Type** The type attribute tells us if that breed is naturally forming or artificial. Optional.

**Size** The size attribute tells us the size that the breed normally grows to. It is a string and cannot be null.

**Weight** The Weight attribute tells us the weight that the breed normally grows to. It is a string and cannot be null.

**Personality** The personality attribute states the common personality type of this breed. It is a string and cannot be null.

**HairLength** The Hair Length attribute tells us the amount of hair typical for this breed. It is a string and cannot be null.

**Origin** The origin attribute tells us the origin from which this breed came from. It is a string and cannot be null.

**Description** The Description attribute holds a short description for this breed. It is a string and cannot be null.

**Temperament** The Temperament attribute holds the temperaments for this breed. It is a string and cannot be null.

**Shedding** Tbe Shedding attribute holds the information on if the breed sheds. It is a string and cannot be null.

**Grooming** The Grooming attribute holds the information on the amount of grooming the breeds needs. It is a string and cannot be null.

**History** The History attribute holds a short history of the breed. It is a string and cannot be null.

**Recognitions** The Recognition attribute hols the information on the recognitions the breed holds. It is a string and cannot be null.

**wikiLink** The wikiLink attribute holds a link to the wikipedia article for the breed. It is a string and cannot be null.

##Adoptable
**ID:** The ID is the primary key for each unique Laureate. It is an integer and cannot be null.

**Name:** The name of the laureate is stored in the name attribute. It is a string and cannot be null.

**Shelter Id** This is the Id of the Shelter that this Adoptable is located at. It is a integer and cannot be null.

**Breed** The breed attribute states the breed of this cat. It is a string and cannot be null.

**Mixed** The mixed attribute states weather this cat is mixed or not. It is a string and cannot be null.

**Age** The age attribute states the age of this cat. It is a string and cannot be null.

**Sex** The sex attribute states the sex of this cat. It is a string and cannot be null.

**Size** The size attribute tells us the actual size of the cat. It is a string and cannot be null.

##Organization
**ID:** The ID is the primary key for each unique Laureate. It is an integer and cannot be null.

**Name:** The name of the laureate is stored in the name attribute. It is a string and cannot be null.

**Address1** The Address1 attribute holds the first part of the Organization's address. It is a string and cannot be null.

**Address2** The Address2 attribute holds the first part of the Organization's address. It is a string and cannot be null.

**City** The City attribute holds the city that this Organization is located. It is a string and cannot be null.

**State** The state attribute holds the the state that this Organization is located. It is a string and cannot be null.

**Zip** The zip attribute holds the zip code of the Organization location. It is a integer and cannot be null.

**Country** The Country attribute holds the country of the Organization location. It is a string and cannot be null.

**Latitude** The Latitude attribute holds the latitude of the Organization location. It is a double and cannot be null.

**Longitude** The longitude attribute holds the longitude of the Organization location. It is a double and cannot be null.

**Phone** The Phone attribute holds the phone number of the Organization. It is a integer and cannot be null.

**Fax** The Fax attribute holds the fax number of the Organization. It is a integer and cannot be null.

**Email** The email attribute holds the email address of the Organization. It is a string and cannot be null.