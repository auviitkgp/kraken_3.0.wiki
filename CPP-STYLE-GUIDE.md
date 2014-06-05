## Naming  

* _Camelcased_ - Name starts with a capital letter, with each word starting with a capital letter and no underscores.

* _camelCased_ – Starting  with a small  letter but all other words starts with a capital letter

* _under_scored_ - all letters in capital separated by underscores.

* _ALL_CAPITALS_ – all letters in capital separated by underscores.

***

> ###  Use Of Naming Types

 1. UnderScore 
* Packages , topics and services, message fields<br>
    for e.g. mission_planner , buoy_detection 
* File names (be descriptive)<br>
  for e.g. action_server.h
* Libraries (don’t insert underscore just after lib prefix)<br>
  for e.g. libmy_great_thing
* Arguments of functions<br>
  for e.g. example_arg
* Variable names <br>
  for e.g. var_name
* Class data members with a trailing underscore added<br>
  for e.g. final_image_ 
* Global variables with leading g_ added<br>
  for e.g. g_min , g_max
* Namespace names<br>

 2. CamelCased
* Class names and other typenames like struct, typedef, enums<br>
  for e.g. ExampleClass
* Message file name<br>
  for e.g. DetectGate

 3. camelCased
* Function and class method names<br>
  for e.g. exampleMethod

 4. ALL_CAPITALS
* constants<br>
    for e.g. MIN , MAX

_[ROS Convention](http://wiki.ros.org/ROS/Patterns/Conventions)_ <br>
_[CppStyleGuide](http://wiki.ros.org/CppStyleGuide)_