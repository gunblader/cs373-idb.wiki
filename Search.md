# Search

##SQLAlchemy Searchable

For the search functionality in CatsGalore.me, we used SQLAlchemy Searchable, which made for easy integration into the current models. Information can be found [here](https://sqlalchemy-searchable.readthedocs.org/en/latest/) on SQLAlchemy Searchable.

To accomplish this we first updated the models with.

First in models.py we added the code below so that they are searchable and vectorized.


```
make_searchable()

@vectorizer(db.Integer)
def integer_vectorizer(column):
    return db.cast(column, db.String)

@vectorizer(db.Float)
def integer_vectorizer(column):
    return db.cast(column, db.String)
```

Then we update each of the models with

```
class MyModel(db.Model):
    query_class   = MyModelQuery
    __tablename__ = 'mymodels'

    id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String(100))
    search_vector = db.Column(TSVectorType('name'))

    def __init__(self, name, search_vector = None):
        self.name = name
        self.search_vector = search_vector

```

Then we added the function in order to make searching our databass

```
def searchCats(search_term):
```