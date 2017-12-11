# Preconditions
In order to develop using WebMVC framework you need:
* Operating System: Linux or Windows
* Server: Apache web server
* Database: MySql (from 4.1 to the latest version)
* Programming language: PHP (from 5.3 to the latest version)

# Installation
To install the framework just download it from Github and create a project based on this directories

# Getting started
Suppose you want to create a simple example that displays 'hello world!' in your browser, how can you do it?
First of all you have to understand the concept of Controller. A controller is a class provided by the framework which goal is to manage the application logic and control the flow of the operations.
Let's create a class in the controllers directory and let's extend it to create a custom controller called Hello World.

```php
use framework\Controller;

class HelloWorld extends Controller
{
    /**
    * A method invoked automatically when the controller is called, Overrides the framework\Controller autorun method
    */
    protected function autorun($parameters = null)
    {
        echo "Hello World!";
    }
}
```

As you can see from the code to create a controller we need to:
* Use the class framework\Controller
* Extend the HelloWorld controller with the class framework\Controller

In this class we have created a protected method called autorun. This method is invoked when a controller is called.
At this point the only thing we have to understand is how can we call a controller and execute the code inside the autorun method to see in the browser the 'Hello World!' string.
In order to do so go into the url bar of a browser and write: 
```
<your_server_location_or_domain>/hello_world
```
For example, if the server is running on localhost just write
```
localhost/hello_world
```
Can you see the Hello World string on your browser? if yes then you have called your first controller. Congratulations!

But how exactly it is translated the url into a controller call?
The url you write calls the autorun method of a custom controller class in the controllers directory.
The syntax changes from lower case and underscores to camel case.
Therefore the framework interprets the hello_world string inserted into the url and transforms it in HelloWorld, after the transformation the HelloWorld autorun method is called.

