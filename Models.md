#Overview

There are 3 main models that back the Cats Galore Database which are Breed, Adoptable, and Organization. 

* A Breed can be connected to any number of Adoptables, and an Adoptable can be connected to any number of Breeds.
* An Organization can be connected to any number of Breeds, and  Breed can be connected to any number of Organizations
* An Adoptable must be connected to one Organization, and an Organization can be connected to any number of Adoptables



#Models
The relationships between the models can be seen below: 

The models were created in python using the SQLAlchemy extension of Flask. You can find more info on these tools [here](http://www.sqlalchemy.org/).
Each model is represented by a class that I wrote as its table representation. In each class, I define the tablename to be its name in our backend Database. I also define variables that correspond with the attributes for that model's database counterpart. The init function is a constructor that takes in the attributes as arguments. The repr function is used to show (print) a representation of an instance of a model. Thinking about the models like tables, each attribute (or class variable) is a column in the table and each instance of the class is a row.

##Breed
**ID:** The ID is the primary key for each unique Laureate. It is an integer and cannot be null.

**Name:** The name of the laureate is stored in the name attribute. It is a string and cannot be null.

##Adoptable
**ID:** The ID is the primary key for each unique Laureate. It is an integer and cannot be null.

**Name:** The name of the laureate is stored in the name attribute. It is a string and cannot be null.

##Organization
**ID:** The ID is the primary key for each unique Laureate. It is an integer and cannot be null.

**Name:** The name of the laureate is stored in the name attribute. It is a string and cannot be null.
