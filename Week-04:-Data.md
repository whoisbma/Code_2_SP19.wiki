## Topics:
f
* constructors & inheritance review
* string splitting, using a local vs. external string to store data, loadStrings()
* external data for Breakout with CSV, Table object
* external data workshop
* loading vs. saving data
* ~~other data formats (xml, json)~~
* ~~for in loops~~

## Designing class constructors:

Remember that classes and objects are constructs defined by you - what information they have and what they do is based on your needs. In the example from class, we explored two possibilities for putting together a constructor for a "Block" object. 

In the first possibility, we took for granted that Block objects would be created by iterating through a grid structure, and the data that was relevant for the constructor, the position, would be based on that iteration.

**in the Block class:**
```
  Block(int i, int j) {
    pos = new PVector(i * blockSize, j* blockSize);
  }
```

**in the setup() function:**
```
// calling the Block constructor for each object
for (int i = 0; i < cols; i++) {
  for (int j = 0; j < rows; j++) {
    blocks[i][j] = new Block(i, j);
  }
}
```

In this version, the Block constructor takes two integers, then calculates the position based on a blockSize variable.

In the second possibility, we decided that we also wanted to be able to create an object at an arbitrary non-grid position, re-creating one of the objects at the mouse position. This means that we probably wouldn't want to supply the constructor with a row and column and rather set up the constructor to take the actual onscreen pixel values of x and y.

**in the Block class:**
```
  Block(int x, int y) {
    pos = new PVector(x, y);
  }
```

**in the setup() function:**
```
// calling the Block constructor for each object
for (int i = 0; i < cols; i++) {
  for (int j = 0; j < rows; j++) {
    blocks[i][j] = new Block(i * blockSize, j * blockSize);
  }
}
```

this means that in `mousePressed()` we could re-create one of the blocks, using the pixel values of `mouseX` and `mouseY` to directly set the position without being constrained by the grid.

```
void mousePressed() {
  blocks[0][0] = new Block(mouseX, mouseY);
}
```

Try to get a solid grasp on the distinction between these two approaches, and imagine what other kinds of needs might call for a different constructor with different arguments.

## Loading data from strings

In class, we used the `String` method `split()` to get data out of an individual string stored in program memory and with `loadStrings()` to get data out of a string stored in an external file.

```
// splits string myStr into an array of values { 1, 2, 3, 4, 5 }
String myStr = "1,2,3,4,5"
String[] splitStr = myStr.split(",");
```

```
// loads an array of strings from a text file called mydata.txt in the folder
loadStrings('mydata.txt');
```

## Loading data from CSVs

If we want to store data externally, strings in a text file is a pretty sloppy way to do things. A CSV is a little better, as we can create one using software like Excel or Google Sheets, and a framework like Processing has objects and methods set up for us to parse those files.

* `Table` object - a representation of a table loaded into your sketch's memory, with lots of methods and other classes to assist with reading the data.  
* `loadTable()`, `saveTable()` - loads and saves, respectively, a csv file from a path relative to the sketch folder. 
* `getRow()` - get a row by the index of the row in the table (0, 1, 2). The row is represented by its own object, a `TableRow`.
* `getInt()`, `getFloat()`, `getString()`, etc. - get a value out of a `TableRow` by type of value. The argument is the index of the column or by the column name (e.g. "x", "y", "w", "h"), if labeled and set up with the "header" argument in `loadTable()`.

See the Processing reference for complete information: [https://processing.org/reference/Table.html](https://processing.org/reference/Table.html)

## Code

* ***w04_00_loadStrings*** is the code from class that we used to load strings from a .txt file. Change the code to create objects for each value instead of only drawing ellipses. This is practice for writing classes. Each class should have a constructor that takes the value stored in the string as an argument, for example `myObjects[i] = new myObject(splitData[i]);` What the class does with that information is up to you.



- take array data in an example, convert to external data
- take my arbitrary data sample, use it
- create more classes and arrays
- use external data with your breakout code to encode multiple "levels" of the game