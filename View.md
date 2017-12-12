# Understand and use the View
A view has the responsibility to show and organize data in graphical structures. This concept is represented in WebMVC with the _View_ class. To create a custom View you have to:
* Create a php file containing the custom view class in the views directory and extend the class with the framework\View class.
* Create an HTML file in the directory _templates_ and associate it to the View, the file must end with .tpl extension in order to be accepted by WebMVC.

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
           // which name is hello_world.html.tpl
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
In the controller we have instantiated the HelloWorldView and we have added the use views\HelloWorldView row. The variables $this->view and $this->model are both inherited from the framework\Controller class.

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
           // which name is hello_world.html.tpl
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

