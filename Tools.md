#Tools

##Front-End

To make your application beautiful, you can find many free web templates online on sites such as [Templated](http://templated.co). Cats Galore!'s front-end used the resources given from the downloaded template and added extra tools and features from [Bootstrap](http://getbootstrap.com) to customize the web pages to our needs. Some useful Bootstrap components used include [Glyphicons](http://getbootstrap.com/components/#glyphicons), [Thumbnails](http://getbootstrap.com/components/#thumbnails), [Responsive Embed](http://getbootstrap.com/components/#responsive-embed), and [Pagination](http://getbootstrap.com/components/#pagination). [Font Awesome](https://fortawesome.github.io/Font-Awesome/icons/) and [Flaticon](http://www.flaticon.com) offers a variety of vector icons you can use for free! We just used a simple icon to make our cat paw print logo.

In order to create dynamic HTML pages for the second phase of our project, we used Flask's framework to connect back-end information to the front-end. Flask uses [Jinja2](http://jinja.pocoo.org/docs/dev/) as a templating language for Python. This allows us to add some logic into our HTML pages. Some logics needed included for loops and if statements. Using Jinja2, statements would be formatted be along the lines of: <br/>```{{% for x in adoptables %}} ... {{% endfor %}}``` and ```{{% if x %}} ... {{% endif %}}```.<br/>Some other examples of default Jinja delimiters include <br/>```{{ ... }}``` for expressions,<br/> ```{{# ... #}}``` for comments, and<br/>```#  ... ##``` for line statements.

In order to grab the information needed from the database to use in the front-end, we had to pass in the information from our <b>app.py</b> file. This file contains routes for the project for links that provide information. In order to pass in database information for the template of each model's use, we had to read the JSON file as a dictionary before passing it to the template files. Here is an example of how it may look:
```
@app.route('/breeds')
@app.route('/breeds/<breed>')
def breeds(breed=None):
    if breed is not None:
    	url = "http://catsgalore.me/api/breeds/" + breed
    	response = urllib.urlopen(url)
    	data1 = json.loads(response.read())
        return render_template('models/breed.html', breed=data['breed'] )
    else:
    	url = "http://catsgalore.me/api/breeds/"
    	response = urllib.urlopen(url)
    	data = json.loads(response.read())
    return render_template('breeds.html', breeds=data['breeds'])
```
As you can see, the URLs link to the JSON information of our breeds database. Passing in the breed's ID gives us the information of the specific breed we want to work with. As I mentioned earlier, ```json.loads(response.read())``` allows the HTML file to dynamically access specific information of the breed by reading it as a dictionary. When rendering the template of the HTML file, ```breed=data['breed']``` passes in the dictionary's data. Now, you can use Jinja2's deliminators to dynamically update the information for the breed to show up on the page correctly. By making the pages dynamic, we do not need to make infinite HTML pages for each specific breed, organization, and adoptable.

##Back-End

####Installing and Setting up Flask

Flask is a web framework for Python that makes running web applications simpler. It is a useful tool to connect your front-end work with the back-end work. With very little code, you can create a simple Hello World application almost immediately.

To get started with Flask on your Mac to run your application locally, you need to first install several things. The first thing you'll need to do is make sure you have pip3 installed. If you do not have it installed, you can open your terminal and use ```sudo apt-get install python3-pip```. Next, you're going to need a virtual environment to run your application on. To get this set up, install virtualenv using ```pip3 install virtualenv``` and then create a virtual environment like this: ```virtualenv .virtualenv```. Now, you can go into your virtual environment by ```cd .virtualenv```. Next, install Flask using ```pip3 install flask```. You should now have everything needed to run a flask application.

Now that everything is installed, creating a very simple Hello World application is easy. Start your virtual environment by changing directories into your virtual environment (```cd .virtualenv```). When you enter ```source bin/activate```, your virtual environment should start up. Next, make a directory for your project (```mkdir HelloWorld```) and then change directories into it (```cd HelloWorld```). Do ```touch helloworld.py``` to create a python file. In your file, add the following:
```
from flask import Flask
app = Flask(__name__)

@app.route('/')
def hello():
    return "Hello World!"

if __name__ == '__main__':
    app.run()
```
Now, go back to your command line and run your app using ```python3 helloworld.py```. Copy and paste the address given into your web browser. Ta da! There is your simple Hello World application.

<strong>Tip:</strong> You can include ```app.debug = True``` in your main function as a really helpful debugger when you run your application on the browser!

If this didn't make too much sense, [here](https://realpython.com/blog/python/flask-by-example-part-1-project-setup/) is a good resource for more information on how to set up Flask.

##Embedding Media Services

Many of the cat pictures used on the home page and as a background are taken from a wallpapers [site](https://wall.alphacoders.com/by_sub_category.php?id=134786&name=Cat+Wallpapers) of cute kittens. The pictures used for model pages are from [Petfinder](https://www.petfinder.com). To embed these photos into your html file, you can follow the general template of this html code:<br/> ```<img src="path/to/your/image.jpg" alt="">```. This awesome [Google Maps Generator](http://embedgooglemaps.com/en/) generates a code for you to painlessly copy and paste into your html file to show a map with a thumbnail to a specific address.