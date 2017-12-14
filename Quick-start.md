# Preconditions
In order to develop using WebMVC framework you need:
* Operating System: Linux, Mac or Windows
* Server: Apache web server with mod_rewrite enabled
* Database: MySql (from 5.0 to the latest version)
* Programming language: PHP (from 5.3 to the latest version) with DOM and mysqli extensions

# Installation
To install the framework:
1. download it from Github
2. create a project in the root folder of your web server
3. import all the directories downloaded from Github into the project folder
4. modify the following lines of config/application.config.php" according to your db and web server
```
/**
 *  MySQL User
 */
define("DBUSER","PUT_YOUR_USERNAME");

/**
 * MySQL Password
 */
define("DBPASSWORD","PUT_YOUR_PASSWORD");

/**
 *  MySQL Database
 */
define("DBNAME","PUT_YOUR_DB_NAME");

/**
 *  MySQL Port
 */
define('DBPORT', '3306');

/**
 * Defines a constant for site URL
 * @note without the ending slash
 * @example: http://localhost/webmvc
 */
define("SITEURL","http://PUT_YOUR_HOST/PUT_YOUR_WEB_FOLDER");
```


# Getting started
Suppose you want to create a simple example that displays 'Hello World!' in your browser, how can you do it?
First of all you have to understand the concept of controller. A controller has the responsibility to handle the logic and the control flow of a software application. Within WebMVC, recurring operations are managed by the class _Controller_ located into the directory framework; to create a custom controller _HelloWorld_ create a HelloWorld.php file in the controllers directory.

![](https://github.com/notafrancescodavid/webmvcframework/blob/master/docs/structure%20WebMVC1.PNG)

Then write a class called HelloWorld that extends the framework\Controller class.  

```php
<?php

namespace controllers;

use framework\Controller;

class HelloWorld extends Controller
{
    /**
    * autorun is invoked automatically when the controller is called. 
    * It overrides the framework\Controller autorun method so that 
    * the expected behavior of the custom controller is executed.
    */
    protected function autorun($parameters = null)
    {
        echo "Hello World!";
    }
}
```

As you can see from the code to create a controller we need to:
* Use the class _framework\Controller_
* Extend it with by writing the subclass _HelloWorld_ 

In  _HelloWorld_ we have created a protected method called _autorun_. This method is invoked when the controller is instantiated.  
At this point the only thing we have to understand is how to instantiate a controller for automatically executing the code inside the autorun method (and finally see inside the browser the 'Hello World!' string).  
In order to do so go into the URL bar of a browser and write: 
```
<your_server_location_or_domain>/hello_world
```
For example, if the server is running on localhost just write
```
localhost/hello_world
```
Can you see the Hello World string on your browser? if yes then you have called your first controller. Congratulations!

But how exactly it is translated the URL into a controller call?
The URL you wrote calls the _autorun_ method of a custom controller class in the controllers directory following two steps. First, WebMVC automatically changes the syntax from lower case and underscores to camel case:

hello_world -> HelloWorld

Then, after this transformation, the autorun method of the HelloWorld controller is called.

# Calling a method with the URL
In the previous example, the _HelloWorld_ controller is called and the _autorun_ method is executed by default.
To call another method we just use the same simple concept of URL translation; consider this code:

```php
<?php

namespace controllers;

use framework\Controller;

class HelloWorld extends Controller
{
    protected function autorun($parameters = null)
    {
        echo "Hello World!";
    }

    /**
    * custom method to be called from the url
    */
    public function concatenateStrings($param1,$param2){
       echo $param1 . " " . $param2;
    }
}
```

We have a new method called _concatenateStrings_ that is public and accepts two parameters. Let's call it from the URL with two custom parameters:

```
localhost/hello_world/concatenate_strings/hello/world1
```

The URL parts have this meaning:
* hello_world -> HelloWorld controller
* concatenate_string -> concatenateString method
* hello -> the value of $param1
* world1 -> the value of $param2

There are no constraints in the type of the parameters; however, it is important that the order of parameters that appear in the URL match the order of the parameters in the defined method.
The output of the call of the _concatenateString_ method, in this case, is: "hello world1"

Feel free to write your own methods to implement the application logic, and pay attention that the methods must be declared as **public**.
Furthermore bear in mind that the URL translation mechanism is possible thanks to the .htaccess file, do not delete it!

What about the Model and View? let's first focus our attention on the View and the way we can link it to the controller. [Learn how to use the View](https://github.com/notafrancescodavid/webmvcframework/wiki/View).