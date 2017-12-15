# What is a model?

A model is a concept strictly related to data management. In an MVC architecture the controller is responsible for the application logic and the view for managing the graphical structures, the model purpose is to retrieve data and return it to the controller.

Similarly to the controller and the view to instantiate a model just extend the _framework\Model_ class. We can continue the example of the previous page where we have shown a list of people. In that example the list was taken from the controller:

```php
//controllers function show people
public function showPeople(){
    $peopleArray = array("Mark","Jack","Natalie","Giulia");
    $this->view->setPeopleBlock($peopleArray);
}
```

However, this is conceptually incorrect, as we said before the model is responsible to retrieve and return data, not the controller. We can now do a simple example of a model and modify the controller to retrieve data from it.

```php
<?php
namespace models;

use framework\Model;

class HelloWorld extends Model
{
    //Gets an array of people.
    public function getPeople()
    {
        return array("Mark","Jack","Natalie","Giulia");
    }
}
```

In order to use the model, the controller has to be modified. Specifically, it has to:
* Instantiate the variable $this->model and pass it to the constructor of the _framework\Controller_ class
* Use the model instantiated to retrieve the array of people through the _getPeople_ method

```php
<?php
namespace controllers;

use framework\Controller;
use views\HelloWorld as HelloWorldView;
use models\HelloWorld as HelloWorldModel;

class HelloWorld extends Controller
{  
    public function __construct() {
        $this->view = new HelloWorldView();
        // set the model variable to an instance of the HelloWorldModel class
        $this->model = new HelloWorldModel();
        parent::__construct($this->view,$this->model);
    }

    public function showPeople(){
        $peopleArray = $this->model->getPeople();
        $this->view->setPeopleBlock($peopleArray);
    }
}
```

# Database interaction

Now that we have understood how to use the model and its conceptual role in the MVC architecture we can modify the previous example and retrieve the array of people from a database.
Before we do so it must be taken into account that:
* WebMVC uses _MySqli_ to interact with the database
* The _$this->sql_ variable and the _$this->setResultSet()_, and _$getResultSet()_ are inherited from the _framework\Model_ class
* The _setResultSet_ method executes a query stored before in the variable _$this->sql_
* The _getResultSet_ method returns the result set of the query executed previously by the _setResultSet_ method
* You must configure the file config\application.config.php. Specifically, you must modify the constants DBHOST, DBUSER, DBPASSWORD, DBNAME and DBPORT (you can find an example of configuration [here](https://github.com/notafrancescodavid/webmvcframework/blob/master/config/application.config.php))

In this example we are going to modify the _models\HelloWorld_ class by taking a result set of people from a database. We are going to assume that you have a table called "people" with only one attribute called "name".
 ________
|** people **| <- table name
 --------
| name   | <- attribute of the table people
 --------
```php

```