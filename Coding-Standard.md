
Camel Case (ex: someVar, someClass, somePackage.xyz).


PSR-2<br>
CakePhp<br>



## Function :<br>
Public function mySite($dataValue,$dataValue1)<br>
{<br>
..............,.......,..,.<br>
}<br>

## Condition : <br> 
 
$sampleVar = myDate("N");<br>

if ($texrCondition!! < "10") <br>
{<br>
  echo "Have a good day!";<br>
}<br> 


  

  
## Loop
for ($numVar = 1; $numVar <= 10; $numVar += 2) <br>
{<br>
    echo "$numVar \n"; <br>
}  <br>
PSR-1 Basic Coding Standard <br>
The more basic parts of PHP coding standards are defined in PSR-<br>
1. For example:<br>
• Only <?php or <?= are allowed for PHP tags<br>
• Files must be in UTF-8 without BOM(Byte Order Mark)<br>
• Namespaces and class names must follow the standards in<br>
PSR-0 and PSR-4<br>
• Class names must be defined in UpperCamelCase<br>
• Class variables must be defined in UPPER_SNAKE_CASE<br>
• Method names must be defined in camelCase<br>
Standard functions in PHP are defined in snake_case but in PSR-<br>
1, method names must be defined in camelCase. There are no
explicit rules for variable and property names, so We can use
whichever style We like, but it is noted that they should be
consistent. For example, defining normal properties in camelCase
and static properties in UpperCamelCase like below:<br>
class Something<br>
{<br>
public $normalPropterty;<br>
public static $StaticProperty;<br>
}<br>PSR-2 Coding Style Guide<br>
PSR-2 is an extension of the PSR-1 coding standard. Some
examples of its contents are:<br>
• We must follow PSR-1 coding standards<br>
• 4 spaces must be used for indents. Using tabs is not allowed<br>
• There is no limit to line length, but it should be under 120
characters, and best if under 80<br>
• We must put a newline before curly braces for classes and
methods<br>
• Methods and properties must be defined with abstract/final first,
followed with public/protected, and finally static.<br>
• We must not put a newline before curly braces in conditional
statements<br>
• We must not put any spaces before ( and ) in conditional
statements<br>
CakePHP and Symfony, which will be explained later on in this
an article, are based on this PSR-2 standard.
Defining ClassesWe must put a newline before { in class definitions.
Also, extends and implements must be written on the same line as the
class name.<br>
class ClassName extends ParentClassName implements Interface1,
Interface2<br>
{<br>
// Class definition<br>
}<br>
If there are too many interfaces for one line, We should put a
newline after implements and write one interface per line like below.
class ClassName extends ParentClassName implements<br>
Interface1,<br>
Interface2,<br>
Interface3,<br>
Interface4<br>
{<br>
// Class definition<br>
}<br>
Since there are quite a few standards that recommend writing { on
the same line like class ClassName {, this may be a style which We
haven't seen before.<br>
Defining Properties<br>
In PSR-2, We must not omit public/protected/private modifiers. In
PHP, properties become public if these are omitted, but because it
is hard to tell if one purposely omitted these modifiers or they just
forgot, We should always explicitly write public. The static keyword
comes next. We must not use var when defining properties because
We can't add any modifiers to var.class ClassName<br>
{<br>
public $property1;<br>
private $property2;<br>
public static $staticProperty;<br>
}<br>
Additionally, We must not define two or more properties with one
statement. We can define properties in the way shown below but it
is prohibited in PSR-2.<br>
class ClassName<br>
{<br>
private $property1, $property2;<br>
}<br>
Methods<br>
Like properties, We must have either one
of public/protected/private and abstract/final comes after them if
used. static is the last modifier. We must not put any spaces before
and after braces, and We must put a newline before curly braces.
Also, We must not put any whitespaces before commas in
arguments and We must put one whitespace after them.<br>
class ClassName<br>
{<br>
abstract protected function abstractDoSomething();<br> final
public static function doSomething($arg1, $arg2, $arg3)<br>
{<br>
// ...<br>
}<br>
}<br>
If there are too many arguments, We can put a newline after ( and
write one argument per line. In this case, We can't write multiplevariables on one line. Also, We should write ) and { on the same
line, separated by a whitespace.<br>
class ClassName<br>
{<br>
public function doSomething(
TypeHint $arg1,
$arg2,
$arg3,
$arg4
) <br>{<br>
// ...<br>
}<br>
}<br>
Please note that We must not put a newline before<br> { <br>in closures.
$closure = function ($a, $b) use ($c) <br>{<br>
// Body<br>
};<br>
Conditional Statements:<br>
For conditional statements,<br>
• We must put one whitespace before (<br>
• We must not put any whitespaces after (<br>
• We must not put any whitespaces before )<br>
• We must put one whitespace after )<br>
Also, use elseif rather than else if.
if ($condition1) {<br>
// ...<br>
} <br>elseif ($condition2) {<br>
// ...<br>
} <br>else {<br>// ...<br>
}<br>
Be careful, else if and elseif are not the complete same
things. elseif is one statement by itself, but else if on the other
hand is interpreted as an if statement in the else of the first if.<br>
if ($condition1) {<br>
// ...<br>
}<br> else if ($condition2) {<br>
// ...<br>
}<br> else {<br>
// ...<br>
}<br>
The syntax above is actually interpreted like below:<br>
if ($condition1) {<br>
// ...<br>
} <br>else {<br>
if ($condition2) {<br>
// ...<br>
}<br> else {<br>
// ...<br>
}<br>
}<br>
For switch statements, case statements must be indented once
from switch, and bodies for the cases must be indented once
from case. When not breaking after any kind of operations in case,
We must write a comment.<br>
switch ($condition) {<br>
case 0:<br>
echo 'First case, with a break';<br>
break;<br>
case 1:<br>
echo 'Second case, which falls through';<br>
// no break<br>
case 2:<br>
case 3:<br>
case 4:echo 'Third case, return instead of break';<br>
return;<br>
default:<br>
echo 'Default case';<br>
break;<br>
}


