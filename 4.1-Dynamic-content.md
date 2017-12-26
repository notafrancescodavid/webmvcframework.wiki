The previous example shows in the browser the static data designed into the _hello_world.html.tpl_ file. Now, consider the common situation where you have to manage data dynamically in your application and the need to show it in the view. In this paragraph, we propose the WebMVC solution to this problem.

## The setVar method and the concept of placeholder
Suppose we have the same hello_world.html.tpl file, but instead of showing a static string or static content, we want to show 'Hello {PersonName}' were {PersonName} can assume different values. With {PersonName} we define a _placeholder_, located somewhere in the template, that we want to substitute with a string representing a name. Here it is the code of the hello_world.html.tpl in which we wish to replace the placeholder {PersonName} with the name Mark.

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
We can change the code of the HelloWorld view and use the setVar method inherited from the framework\View class to replace {PersonName} with the name of a person.  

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

    public function setPersonName($name){
        // setVar is a method inherited from the framework\View class
        $this->setVar("PersonName",$name);
    }
    
}

```

In the code above we have added a method `setPersonName($name)` that can be used to replace the placeholder `{PersonName}` with the value contained in $name. At runtime, by invoking **setPersonName("Mark")**, the static HTML will be dynamically modified as follows:

```html
<html>
    <head>
        <title>Hello</title>
    </head>
    <body>
        <p>Hello Mark</p>
    </body>
</html>
```

Bear in mind that:
* If multiple placeholders {PersonName} are in a single HTML file then they will be all replaced in one single setVar code.
* You must call a setVar method after the view has been initialized in the controller.
* You must not call two times the same setVar, because if no placeholder will be found then an exception will be thrown.

Finally, we rewrite our HelloWorld controller class to call the setPersonName($name) method. The controller provides the method sayHello in order to accept the sayHello command from the user's browser. However, the management of the presentation template is now done by the view HelloWorldView.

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
Now you can run the controller's method with a parameter to say hello to a person. Simply type from URL the following address:

`http://localhost/hello_world/say_hello/Mark` , and then try a second invocation with the parameter's value John:
 
`http://localhost/hello_world/say_hello/John`  
  
Your output will be:   

**Hello Mark**   
**Hello John** 

Note that the invocation for the execution of the method sayHello is exactly the same of our first example shown in the section "running a controller". However, here the execution mechanism is completely different: the responsibility to handle the presentation is now of HelloWorldView that manages the HTML template hello_worls_html_tpl in order to dynamically render the output. This mechanism reflect the work separation of MVC architectures as we shall see in the following sections.

Next section: [dynamic block](https://github.com/notafrancescodavid/webmvcframework/wiki/4.2-Dynamic-block)
