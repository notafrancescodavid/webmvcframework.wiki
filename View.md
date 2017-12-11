A view has the responsibility to show and organize data in graphical structures. This concept is represented in WebMVC with the _View_ class. The same concept of the controller has applied here: to create a custom View you have to:
* extend the class of the framework (framework\View)
* Create an HTML file in the directory _templates_ and associate it to the View, the file must end with .tpl extension in order to be accepted by WebMVC.

First of all let's analyze a first simple example that shows you how to create and integrate the view with the controller. In the example below we create a View called HelloWorldView that uses an HTML file.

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
           // if no template has been passed as a parameter instantiate a template (HTML file)
           // which name is hello_world.html.tpl
           $tplName = "/hello_world";
        }
        // call the constructor of the View class of the framework passing the template name to it
        parent::__construct($tplName);
    }
    
}

```
As you can see from the code above we have extended the class framework\View and we have called a constructor having a parameter representing the name of the file to be manipulated by the view.
To integrate the HelloWorldView with the controller let's consider and change the controller code shown in the [previous page]().

How can we integrate the 

So why we need to manipulate a HTML file with a view?

