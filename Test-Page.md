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








