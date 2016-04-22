# Search

##SQLAlchemy Searchable

For the search functionality in CatsGalore.me, we used SQLAlchemy Searchable, which made for easy integration into the current models. Information can be found [here](https://sqlalchemy-searchable.readthedocs.org/en/latest/) on SQLAlchemy Searchable.

To accomplish this we first updated the models with.
Python```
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