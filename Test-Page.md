### DART CONCEPTS
- Variables are objects
- Numbers, functions, Null are all objects
- Dynamic variable declaration (infering types)


### OBJECT BASICS
Real Objects:  
**STATE**     - Describes what the object is.  
**BEHAVIOUR** - Describes what the object does.  

Software Objects:  
**STATE** --> Stored in **FIELDS**  
**BEHAVIOUR** --> Show as **METHODS** 

Example: A BIRD Object:

	FIELDS		METHODS
	Colour		Sing
	Breed		Fly
	Wingspan	Eat
	Hunger		Make Nest

Benefits of using objects:
- Modularity
- Code re-use
- Hiding state information
- Debugging ease


### VARIABLES

- Variables in Dart are not stored but are references to an object that contains the value.
- Default value for variables = null (because they are objects)
- Using the 'var' keyword creates a dynamic variable
	
e.g.  
int myNum = 10; //Variable type set to integer  
var myNum = 10; //Value assigned infers the variable is of type int  

Data Types:
- Numbers
- Strings
- Boolean
- Lists
- Maps
- Runes
- Symbols

### STRING INTERPOLATION
- String Interpolation is basically string 'formatting'.
- Allows use of variables which are not strings to be used inside another string.
- Syntax is dollars sign follwed by curly braces e.g. ${}

Example:  
```
int num = 42;
String myString = 'The number is equal to ${num}';
print(myString);
Output>> The number is equal to 42
```
- Strings are indexed the same as lists and start at zero.
- Strings are immutable so unlike lists the values cannot be changed.

Note: In Dart2 the curly braces do not have to be used, $num would be valid.

### LISTS
- To declare a list use the 'var' keyword and square brackets.
- Lists are dynamic and therefor infer the type from the list values.
- Items in a list are indexed and this starts at zero.
- To set the list type use List<>.
- For different types in the same list use List<dynamic>.

e.g.  
```
Inferred: var myList = [1, 2, 3, 4, 5];
Set Type: List<int> myList = [1, 2, 3, 4, 5];
Dynamic: List<dynamic> myTypesList = [true, 66, 'Hello';
```
- To get the value 3 from the list: print(myList[2]);
- To change the value of 3 from the list: myList[2] = 33;
- To append a value to the end of the list: myList.add(6);


### MAPS
- Maps are key:value pairs.
- To declare a Map use the 'var' keyword and curly braces.
- Keys and values can be of any data type.
- To set the map type use Map<key, value>.
- For different types in the same map use Map<dynamic, dynamic>.

e.g.  
```
Inferred: var myMap = {1: 'one', 2: 'two', 3: 'three'};
Set Type: Map<int, String> myMap = {1: 'one', 2: 'two', 3: 'three'};
Dynamic: Map<dynamic, dynamic> myDyna = {true: 'yes', 6: 'Six'};
```
- Getting elements and changing them are the same as lists.
- To add a new item: myMap[4] = 'four';
- To create an empty Map using the Map constructor: var myMap = Map();

### IF AND LOOPS
**IF** Statement:
```
if (condition) {
  statement;
} else if (condition) {
  statement;
} else {
  all conditions are false;
}
```

**FOR** Loop:
```
for (iterator = <value>; iterator <condition>; iterator <step>( {
  statement;
}
```

**WHILE** Loop:
```
<set iterator value>
while (condition) {
  statement;
  <increment/decrement iterator>;
}
```

**DO WHILE** Loop:
```
<set iterator value>
  do {
    statement;
    <increment/decrement iterator>;
  } while(condition);
}
```
### OPERATORS
- Operators are symbols that instruct the computer to do a certain operation.
- Equality and relational operators return boolean values e.g. true or false.

**Arithmetic:**  
[  +  -  /  *  ~/  %  ]

**Equality and Relational:**  
[  ==  !=  <  >  <=  >=  ]

**Assignment:**  
[  +=  -=  *=  /=  ??=  ]

**Type Test:**  
[  is  !is  as  ]

**Logical:**  
[  &&  ||  !  ]

**Bitwise, Shifting:**  
[  &  ^  |  ]


### FUNCTIONS

- Functions are objects
- They can return values (Example 1)
- If no value is returned then null is used
- The Main() function is run first
- Void is used if function returns no value (Example 2)
- Can be called from inside other functions (Example 3)

Example 1:
```
int addNumbers(a, b) {
  int c;
  c = a + b;
  return c;
}

void main() {
  print(addNumbers(4, 6));
  // will output the value 10
}
```

Example 2:
```
void printString(String string) {
  print(string);
}

void main() {
  printString('Hello World');
}
```

Example 3:
```
int addNumbers(a, b) {
  int c;
  c = a + b;
  printString('Calculating ...');
  return c;
}

void printString(String string) {
  print(string);
}

void main() {
  print(addNumbers(4, 6));
}
```

**Shorthand Syntax:**

Take the following function ...
```
void printer(String s) {
  print(s);
}
```
Can be written as ...
```
void printer(String s) => print(s);
```

**Parameters:**

Parameters can be:
- Required
- Optional
- Default

Optional parameters can be:
- Positional
- Named

**Optional** Parameters:  
Use square brackets to denote optional parameters.  
e.g. parameter 3 is optional  
void namePrint(String name1, String name2, [String name3]) {}  

**Named** Parameters:  
Used curly braces to denote Named parameters.  
e.g. parameters 2 and 3 are named  
void namePrint(String name1, {String name2, String name3}) {}  
Note: Named parameters can be called in any order  
e.g.  
namePrint('Jack', name3:'Emma', name2:'Duncan');  

**Default** Parameters:  
Assign default values as follows  
void namePrint({String name1='Jack', String name2='Emma', String name3='Duncan'}) {}  
Calling the function with no parameters - namePrint(); - would print out all 3 names  
Defaults can be replaced  
e.g.  
namePrint(name2:'Janet'); would replace Emma with Janet and others would remain as default values  

### CLASSES

Classes contain instance variables and methods.

**Instance Variables:**
```
class Dog {
  String name = 'Scooby';
  double weight = 16.6;
  bool hungry = true;
}

void main() {
  var doggy = Dog();
  print(doggy.name); //print name from the class
  doggy.weight = 15.5; //change value of weight in the class
}
```

### METHODS

**Constructors:**
- Special functions which are run when an object is created.
- Used to modify instance variables.
- Constructors have the same name as the class.
- Use 'this' to identify variables belonging to the constructor.
```
class Dog {
  String name;
  double weight;
  bool hungry;
  // constructor below  
  // shorthand would be Dog(this,name, this.weight, this.hungry);  
  Dog(String name, double weight, bool hungry) {
    this.name = name;
    this.weight = weight;
    this.hungry = hungry;
  }
  // method below  
  void feed() {
    //if called sets hungry to false and increments weight by one
    hungry = false;
    weight++;
  }
}

void main() {
  var dogObject = Dog('ScooblyDoo', 17.8, true); //set values
  dogObject.feed(); //feed the dog
  print(dogObject.weight); //weight will now be 18.8
}
```
### EXCEPTIONS

Example of catching a divide by zero error.
```
void main() {
  int a = 12;
  try {
    int b = a ~/ 0;
  } catch(e) {
    print(e);
  }
}
```
**FINALLY Keyword:**
Used when handling an error but still need something to be done with the program operation.
```
void main() {
  int a = 12;
  try {
    int b = a ~/ 0;
  } catch(e) {
    print(e);
  } finally {
    print('finally block');
  }
  print('Continue program')
}
```






