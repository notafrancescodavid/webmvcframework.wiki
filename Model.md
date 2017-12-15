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

In this example we are going to modify the _models\HelloWorld_ class by taking a result set of people from a database. We are going to assume that you have a table called "people" with only one attribute called "name" (which type is VARCHAR) and that the rows of the table will have these values: "Mark","Jack","Natalie" and "Giulia".
 ________
| people | <- table name
 --------
| name   | <- attribute of the table people
 --------

For simplicity, we are going to change only the methods of the classes previously shown

```php
//getPeople method of views\HelloWorld class
public function getPeople()
{
    $this->sql = "SELECT * FROM people";
    $this->updateResultSet();
}
```

now we can change the controller's method showPeople.

```php
//showPeople method of controllers\HelloWorld class
public function showPeople(){
   $peopleResultSet = $this->model->getPeople();
   $this->view->setPeopleBlock($peopleResultSet);
}
```

and finally, we can change the view.

```php
//setPeopleBlock method of views\HelloWorld class
public function setPeopleBlock($peopleResultSet){
    $this->openBlock("PeopleListNames");

    while ($person = $peopleResultSet->fetch_object()) {
       $this->setVar("PersonName",$person->name);
       $this->parseCurrentBlock();
    }
    $this->setBlock();
} 
```

Now we can summarise what we have done in the HelloWorld example in the previous pages:
* We have created the controllers\HelloWorld class and we have seen how to call it from the URL and how to call a method from the URL
* We have then created the views\HelloWorld class and we have linked it to the hello_world.html.tpl file. Moreover, we have set some dynamic variables (represented by people names) and we have introduced you to the concept of a block.
* Finally we have created the models\HelloWorld class and we have taken the result set of people from a database.

Pay attention to the flow of operations over time
1. The URL calls a controller autorun method or custom method (either with or without parameters)
2. The controller runs a method and retrieves data from the model
3. The data retrieved from the model now is under the controller and is sent to the view
4. The view shows the data.

In the next page we are going to talk about how to organize your project in subsystems. [See how to organize subsystems in your project.]()