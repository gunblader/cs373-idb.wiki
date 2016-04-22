# Search

##Backend - SQLAlchemy Searchable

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

Then we added the function in order to make searching our database. This returns a dict with the "and" and "or" results, each a key in the dict, which contains another dicts with adoptables, organizations and breeds as keys. In these a list of each is contained.

```
def searchCats(search_term):
```

Which ultimately make a call similar to

```
results = search(MyModel.query, "search query")
```

This will return MyModel instances in he database which matched the criteria of the search query.

In order to implement "or" searching we inserted " or " in place of every space in the search query, and for "and" searching we passed the query as given.

##Frontend

Because we used a template, adding a search bar to the navigation bar did not work out too pretty. Not only did the search bar not fit well, but it messed up our navigations. Instead, we added the search bar into our menu slide out. Although we realize that this may be bad UX, we sacrificed our UX for a better UI. To add a simple search bar, we added a code like this: <br/>
```<form name="theform" METHOD="get" ACTION="/search">```<br/>
```<input name="q" type="search" class="form-control" id="search" placeholder="Search..." />```<br/>
In our app.py, we had to take into account of the search query the user inputs and call a function in order to pull data back.
```@app.route('/search')
def search_results(query=None):
	query = request.args.get('q')
	if query is not None:
		data = searchCats(query)
		return render_template("search.html", results=data, query=query)```