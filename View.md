# Understand and use the View
A view has the responsibility to organize and show data in graphical structures. This responsibility is managed in WebMVC by means of the _View_ class that provides a set of common methods for your web applications. To create a custom View you have to:
* Create a php file containing the custom view class in the views directory and extend the class with the framework\View class.
* Create an HTML file in the directory _templates_ and associate it to the View; the file must end with .tpl extension in order to be accepted by WebMVC.

First of all let's analyze a simple example that shows you how to create and integrate the view with the controller. In the example below we create a View called HelloWorldView that uses an HTML file.

![](https://github.com/notafrancescodavid/webmvcframework/blob/master/docs/helloWorldView.PNG)

```php
<?php

namespace views;

use framework\View;

class HelloWorldView extends View
{
    /**
    * Object constructor.
    *
    * @param string|null $tplName The html template containing the static design.
    */
    public function __construct($tplName = null)
    {
        if (empty($tplName)){
           // if no template has been passed as a parameter instantiate 
           // a template (HTML file)
           // whose corresponding file name is hello_world.html.tpl
           $tplName = "/hello_world";
        }
        // call the constructor of the View class of the framework by
        // passing the template name to it
        parent::__construct($tplName);
    }
    
}

```
As you can see from the code above we have extended the class framework\View and we have called a constructor having a parameter representing the name of the file to be manipulated by the view.
To integrate the HelloWorldView with the controller let's consider and change the controller code shown on the [previous page](https://github.com/notafrancescodavid/webmvcframework/wiki/Quick-start).

```php
<?php

namespace views;

namespace controllers;

use framework\Controller;
use views\HelloWorldView;

class HelloWorld extends Controller
{  
    public function __construct() {
        // set the view variable to an instance of 
        // the HelloWorldView class
        $this->view = new HelloWorldView();
        $this->model = null;
        parent::__construct($this->view,$this->model);
    }

    protected function autorun($parameters = null) {
        //empty method for the moment, we 'll fill it later with some code
    }
}
```
In the controller we have added the use views\HelloWorldView row also instantiating the HelloWorldView class within the constructor of HelloWorld controller class. Both the variables $this->view and $this->model are inherited from the framework\Controller class.

By the way this is the possible content of the hello_world.html.tpl file.

```html
<html>
    <head>
        <title>Hello World</title>
    </head>
    <body>
        <p>Hello World!</p>
    </body>
</html>
```

So what do we expect from the execution of this code and how we execute it?
* We expect to output the HTML file to the browser and therefore to see what's inside hello_world.html.tpl file.
* We execute it by running the controller 
```
localhost/hello_world
```

# WebMVC View Most used facilities
Until now it seems we are just adding complexity to something that is simple. However, consider the common situation where you have to manage data dynamically in your application and how to show it in the view. How can we face this challenge in the most elegant way? In the next paragraphs we'll show the solution to this problem.

## The setVar method and the concept of placeholders
Suppose we have the same hello_world.html.tpl file, but instead of showing a static string or static content, we want to show 'Hello {PersonName}' were person name can assume different values. {PersonName} is a placeholder and we want to substitute it with a string representing a name. Let's change the code of the HelloWorldView and let's use the setVar method inherited from the framework\View class to replace {PersonName} with the name of a person.


```php
<?php

use framework\View;

class HelloWorldView extends View
{
    /**
    * Object constructor.
    *
    * @param string|null $tplName The html template containing the static design.
    */
    public function __construct($tplName = null)
    {
        if (empty($tplName)){
           // if no template has been passed as a parameter 
           // instantiate a template (HTML file)
           // whose corresponding file name is hello_world.html.tpl
           $tplName = "/hello_world";
        }
        // call the constructor of the View class of the framework passing 
        // the template name to it
        parent::__construct($tplName);
    }

    public function setPersonName($name){
        // setVar is a method inherited from the framework\View class
        $this->setVar("PersonName",$name);
    }
    
}

```

In the code above we have added a method setPersonName($name) that can be used to replace that placeholder in the HTML file that will be then shown in the browser.
Bear in mind that:
* If multiple placeholders {PersonName} are in a single HTML file then they'll all be replaced in one single setVar code.
* You must call a setVar method after the view has been initialized in the controller
* You must not call two times the same setVar, because if no placeholder will be found then an exception will be thrown

Let's rewrite our HelloWorld controller class in order to display a personName and let's call it from the URL bar:

```php
<?php

namespace controllers;

use framework\Controller;
use views\HelloWorldView;

class HelloWorld extends Controller
{  
    public function __construct() {
        // set the view variable to an instance of the HelloWorldView class
        $this->view = new HelloWorldView();
        $this->model = null;
        parent::__construct($this->view,$this->model);
    }

    public function sayHello($name) {
        $this->view->setPersonName($name);
    }
}
```
Here it is the code of the hello_world.html.tpl file modified.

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
Output of the example 'Hello Mark'.

## Blocks
What if you want to show a list of people, because you have an array of people names?
With the framework you use the concept of blocks. A Block is nothing more than a piece of html code that has to be repeated more times.
How can you create a block?
Let's consider the hello_world.html.tpl file and let's change just few lines to have a unordered list with one single generalized list item.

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
Remember we want to create a html file with more <li> tags were each <li> contains a string Hello followed by a name of a person.
In the example above two HTML comments has been added in the HTML file, and they together wrap the recurrent aspect of the html file. This comments represent the BEGIN and the END of a block which name is "PeopleListNames". This means that WebMVC will be able to recognize the block. Now we can create a code in the HelloWorldView and HelloWorld controller in order to show an array of people in the unordered list.

```php
<?php

namespace views;

use framework\View;

class HelloWorldView extends View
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
        $length = count($arrayOfPeople);
        for($i = 0; $i < $length; $i++){
           $this->setVar("PersonName",$arrayOfPeople[$i]);
           $this->parseCurrentBlock();
        }
        $this->setBlock();
    }
    
}
```
We have created a metod in the view that uses the block and repeats it for all the people in the array received as a parameter, specifically we have:
* Considered the block with the openBlock method inherited from framework\View
* Set the person name in the placeholder with the setVar method
* For each repetition of the block we have parsed it
* Finally we have "closed" the block and therefore told to WebMVC to do not consider it anymore with the setBlock method

Now the only thing we need to do is to change the HelloWorld controller in order to execute the example.

```php
<?php

namespace controllers;

use framework\Controller;
use views\HelloWorldView;

class HelloWorld extends Controller
{  
    public function __construct() {
        // set the view variable to an instance of the HelloWorldView class
        $this->view = new HelloWorldView();
        $this->model = null;
        parent::__construct($this->view,$this->model);
    }

    public function showPeople(){
        $peopleArray = array("Mark","Jack","Natalie","Giulia");
        $this->view->setPeopleBlock($peopleArray);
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