## Topics:

* constructors & inheritance review
* string splitting, using a local vs. external string to store data, loadStrings()
* external data for Breakout with CSV, Table object
* external data workshop
* loading vs. saving data
* ~~other data formats (xml, json)~~
* ~~for in loops~~

## Constructing classes

Remember that classes and objects are constructs defined by you - what information they have and what they do is based on your needs. In the example from class, we explored two possibilities for putting together a constructor for a "Block" object. 

In the first possibility, we took for granted that Block objects would be created by iterating through a grid structure, and the data that was relevant for the constructor, the position, would be based on that iteration.

in the Block class:
```
  Block(int i, int j) {
    pos = new PVector(i * blockSize, j* blockSize);
  }
```

in global scope: 
```
// creating a 2d array of Block objects
Block[][] blocks = new Block[cols][rows];
```

in the setup() function:
```
// calling the Block constructor for each object
// note the constructor is set up 
for (int i = 0; i < cols; i++) {
  for (int j = 0; j < rows; j++) {
    blocks[i][j] = new Block(i, j);
  }
}
```

In the second possibility, we decided that we also wanted to be able to create an object at an arbitrary non-grid position, re-creating one of the objects at the mouse position.
  

hw notes: (to be clarified)
- take array data in an example, convert to external data
- take my arbitrary data sample, use it
- create more classes and arrays
- use external data with your breakout code to encode multiple "levels" of the game