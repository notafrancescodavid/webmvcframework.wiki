# Understand and use the View
A view has the responsibility to organize and show data in graphical structures. This responsibility is managed by the _View_ class of the framework that provides a set of common methods for data presentation.  
To create a custom View you have to:
* Create a new PHP file containing the custom View class inside the _views_ directory 
* The created custom View must extend the _framework\View_ base class.
* Create an HTML static design into a file and save it the directory _templates_. The file must have a .tpl extension in order to be accepted by WebMVC. Note that the template file must be written only by using client-side technologies like HTML, JavaScript or CSS code. This is a constraint specially designed in WebMVC to avoid mixing between server-side and client-side technologies within a single source code file
* In order to render out the static HTML design of a Template, WebMVC let you design a custom View class, that extends _framework\View_,  and that will be responsible for managing the template file and producing the output inside the browser.  
See the code organization of the Controller, View and Template showed in the figure below.

![](https://github.com/notafrancescodavid/webmvcframework/blob/master/docs/structure%20WebMVC2.PNG)

We shall use the same class name, that is HelloWorld, for both the controller and the view. The same convention will be applied to the model class in the following section. The unique identification of a name is possible using the concept of the namespace as shown in the next example; this convention allows avoiding the proliferation of names in complex projects. The example shows how to create a view called HelloWorld and how to integrate it with the controller; the view Helloworld uses the HTML file hello_world.tpl.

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
           // if no template has been passed as a parameter instantiate 
           // a template (HTML file)
           // whose corresponding file name is hello_world.html.tpl
           $tplName = "/hello_world";
        }
        // call the constructor of the View class of the framework passing 
        // the template name. The View will load the file corresponding to $tplName
        parent::__construct($tplName);
    }
    
}

```
As you can see from the code above we have extended the class framework\View and we have called a constructor having a parameter representing the name of the file to be manipulated by the view.
To integrate the HelloWorld view with the controller we need to change the [controller code](https://github.com/notafrancescodavid/webmvcframework/wiki/Quick-start) shown on the previous page:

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
        
        // invokes the autorun method of the class Controller
        parent::__construct($this->view);
    }
}
```
In the HelloWorld controller, we have declared the use of views\HelloWorld also giving it the alias HelloWorldView. Then, we instantiate the HelloWorldView class within the constructor. The variable $this->view is inherited from the framework\Controller class.

Finally, the following code shows the simple content of the hello_world.html.tpl file managed by the view _HelloWorld_:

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

Now, how we can simultaneously execute these source code files and what do we expect from the execution of them?
* We can simultaneously execute them just by instantiating the controller, so type into your browser
```
localhost/hello_world
```
* We expect to output the static HTML content, placed inside the _hello_world.html.tpl_ file, to the browser


# WebMVC View frequently used functionalities
The previous example shows in the browser the static data designed into the _hello_world.html.tpl_ file. Right now, consider the common situation where you have to manage data dynamically in your application and the need to show it in the view. In the next paragraphs, we propose the WebMVC solution to this problem.

## The setVar method and the concept of placeholders
Suppose we have the same hello_world.html.tpl file, but instead of showing a static string or static content, we want to show 'Hello {PersonName}' were person name can assume different values. {PersonName} is a placeholder, located somewhere in the template, that we want to substitute with a string representing a name. We can change the code of the HelloWorld view and use the setVar method inherited from the framework\View class to replace {PersonName} with the name of a person.


```php
<?php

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
We can extend the idea of substitution of a placeholder with a single name to the case where we have to render in output a list of names. With the framework you can use the concept of blocks. A block is nothing more than a piece of html code that has to be repeated many times.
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
     1. Set the person name in the placeholder with the setVar method
     2. Call the parseCurrentBlock() to continue the processing of the next elements of arrayOfPeople
* Finally, by calling _setBlock_, we close the previously open block and output the result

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

In the previous examples we have seen how to instantiate a controller and a view, and how to link them. In a MVC architecture the third most important element is the model. In the [next page]() we are going to describe what is a model and how to use it properly in the context of the WebMVC framework.