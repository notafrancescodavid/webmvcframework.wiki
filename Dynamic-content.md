
# WebMVC View frequently used functionalities
The previous example shows in the browser the static data designed into the _hello_world.html.tpl_ file. Right now, consider the common situation where you have to manage data dynamically in your application and the need to show it in the view. In the next paragraphs, we propose the WebMVC solution to this problem.

## The setVar method and the concept of placeholders
Suppose we have the same hello_world.html.tpl file, but instead of showing a static string or static content, we want to show 'Hello {PersonName}' were person name can assume different values. {PersonName} is a placeholder, located somewhere in the template, that we want to substitute with a string representing a name. We can change the code of the HelloWorld view and use the setVar method inherited from the framework\View class to replace {PersonName} with the name of a person.


```php
<?php
namespace views;
use framework\View;

class HelloWorld extends View
{
    /**
    * Object constructor.
    *
    * @param string|null $tplName The html template containing the static design.
    */
    public function __construct($tplName = null)
    {
        if (empty($tplName)){
           $tplName = "/hello_world";
        }
        parent::__construct($tplName);
    }

    public function setPersonName($name){
        // setVar is a method inherited from the framework\View class
        $this->setVar("PersonName",$name);
    }
    
}

```

In the code above we have added a method setPersonName($name) that can be used to replace the placeholder {PersonName} with the value contained in $name in the HTML file that will be then shown in the browser.
Bear in mind that:
* If multiple placeholders {PersonName} are in a single HTML file then they will be all replaced in one single setVar code.
* You must call a setVar method after the view has been initialized in the controller.
* You must not call two times the same setVar, because if no placeholder will be found then an exception will be thrown.

Let's rewrite our HelloWorld controller class in order to display a personName and let's call it from the URL bar:

```php
<?php

namespace controllers;

use framework\Controller;
use views\HelloWorld as HelloWorldView;

class HelloWorld extends Controller
{  
    public function __construct() {
        // set the view variable to an instance of the HelloWorldView class
        $this->view = new HelloWorldView();
        parent::__construct($this->view);
    }

    public function sayHello($name) {
        $this->view->setPersonName($name);
        $this->render();
    }
}
```
Here it is the code of the hello_world.html.tpl in which we wish to replace the placeholder {PersonName} with the name Mark.

```html
<html>
    <head>
        <title>Hello</title>
    </head>
    <body>
        <p>Hello {PersonName}</p>
    </body>
</html>
```

Now you can run the controller's method with a parameter to say hello to a person!
e.g. 
```
localhost/hello_world/say_hello/Mark
```
Output of the example:
'Hello Mark'.

## Blocks
We can extend the idea of substitution of a placeholder with a single name to the case where we have to render in output a list of names. With the framework you can use the concept of blocks. A block is nothing more than a piece of html code that has to be repeated many times. The management of blocks is a useful feature, for example, when we have to render in output a list of records from a database.
How can you create a block?
Consider the hello_world.html.tpl file again and change just few lines to have an unordered list with one single generalized list item.

```html
<html>
    <head>
        <title>Hello</title>
    </head>
    <body>
        <ul>
            <!-- BEGIN PeopleListNames -->
            <li>Hello {PersonName}</li>
            <!-- END PeopleListNames -->
        </ul>
    </body>
</html>
```
Remember we want to create a HTML file with more list-item tags were each list-item contains a string Hello followed by a name of a person.
In the example above two HTML comments has been added in the HTML file, and they together wrap the recurrent aspect of the HTML file. Also, note that comment does not invalidate standard HTML syntax. These comments represent the BEGIN and the END of a block which name is "PeopleListNames". This means that WebMVC will be able to recognize the block. Now we can create a code in the HelloWorld view and HelloWorld controller in order to show an array of people in the unordered list.

```php
<?php

namespace views;

use framework\View;

class HelloWorld extends View
{

    public function __construct($tplName = null)
    {
        if (empty($tplName)){
           $tplName = "/hello_world";
        }
        parent::__construct($tplName);
    }

    public function setPeopleBlock($arrayOfPeople){
        $this->openBlock("PeopleListNames");
        foreach($arrayOfPeople as $people){
           $this->setVar("PersonName",$people);
           $this->parseCurrentBlock();
        }
        $this->setBlock();
    } 
    
}
```
We have created a method in the view that uses the block _PeopleListNames_ and processes it with all the values contained into _arrayOfPeople_ received as a parameter; specifically, we:
* Consider the block _PeopleListNames_ with the openBlock method inherited from framework\View. This means that each action of the setVar method is restricted to the HTML contained inside the block. 
* Then, for each element of the arrayOfPeople, we: 
     1. Call the setVar method to set the placeholder {PersonName} value with the element value;
     2. Call the parseCurrentBlock() to instruct the View to process the opened block but also, to prepare it for a new processing. This means that all the placeholders contained in the block could be still valorized with _setVar_  ;
     3. Loop to the next element of arrayOfPeople.
* Finally, after processing all elements of arrayOfPeople and exiting from foreach loop,  by calling _setBlock_ we close the previously opened block and its content, valorized with all elements of arrayOfPeople, could now be shown.

Now the only thing we need to do is to change the HelloWorld controller in order to execute the example.

```php
<?php

namespace controllers;

use framework\Controller;
use views\HelloWorld as HelloWorldView;

class HelloWorld extends Controller
{  
    public function __construct() {
        // set the view variable to an instance of the HelloWorldView class
        $this->view = new HelloWorldView();
        parent::__construct($this->view);
    }

    public function showPeople(){
        $peopleArray = array("Mark","Jack","Natalie","Giulia");
        $this->view->setPeopleBlock($peopleArray);
        $this->render();
    }
}
```

Now you can run the controller's method to say hello to a list of people!
e.g. 
```
localhost/hello_world/show_people
```
Output of the example:
* Hello Mark
* Hello Jack
* Hello Natalie
* Hello Giulia

In the previous examples we have seen how to instantiate a controller and a view, and how to link them. In a MVC architecture the third most important element is the model. In the [next page](https://github.com/notafrancescodavid/webmvcframework/wiki/4.-Model) we are going to describe what is a model and how to use it properly in the context of the WebMVC framework.