                        
                                ****CODING STANDARD (PHP)****                                  

Variable Names:
             •  Use all lowercase letters
              • Use '_' as the word separator.
Normal Variable:
Example:
<?php
$var = “hello world”;
?>
Dynamic variable:
Example:
          <?php
           $$var
           ?>

Constant Name:
PHP provides a large number of predefined constants to any script which it runs.
Example:
define (“_THREE_”, “third value”);

Method Name:

 GET Method:
The GET method sends the encoded user information appended to the page request. The PHP provides $_GET associative array to access all the sent information using GET method.
Example:

<?php
If($_GET[“name”] || $_GET[“age”])
{
.
.
.
      exit ();
}
?>

POST Method:

The POST method transfers information via HTTP headers. The PHP provides $_POST associative array to access all the sent information using POST method.

<?php
If($_POST[“name”] || $_POST[“age”])
{
.
.
.
      exit ();
}
?>

Package and Module Name:
Package or module name should in lower case and short. For multiple word variable the should in “lower_case_with_ underscores”.

Class Name:
Class names will be used as camelCase convention.
Example:
class Myclass:
.
….. x = 5;
There is also Train- case (lowercase, but first letter uppercase, separated by hyphens)

Exception name:
PHP has an exception model similar to that of other programming languages. An exception can be thrown, catch, try, or finally.


Indentation:
•	Indentation. Spacing and indentation should be consistent throughout the code. Many developers choose to use 4-space.
•	Spacing.
Example:

                   function foo () { x = 2; print($x); } function bar() { print(1); } 
