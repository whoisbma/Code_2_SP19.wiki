## Topics:

* modulus operator tricks
* text adventures, CYOA, twine
* simple CYOA data model
* in class work

## Modulus tricks:

The modulus operator is convenient for achieving certain results. See w06_00_modulus for two examples of such.

The first, on line 13, uses the modulus operator to do something every 30 frames the sketch is running. Because the modulus returns the remainder of a division between the two operands, this conditional will only be true when `frameCount` is a multiple of 30 (e.g. 30, 60, 90, 120 etc.).

```
  if (frameCount % 30 == 0) {
    if (c == 255) {
      c = 0;
    } else {
      c = 255;
    }
  }
```

The second, on line 23, uses the modulus operator to create a kind of loop. By adding 1 to `x`, then dividing the result against `width`, the remainder will increase until it reaches `width`, then return to zero, then count up to `width` again, and on and on.

```
  x = (x + 1) % width;
```

## Choose Your Own Adventure (CYOA) data model:

In class I proposed that our CYOA prototype would have three basic properties - every scene would display some text, display some options associated with the scene, and those options would connect to other scenes. In w06_01_CYOA this manifests in an array of Strings called *descriptions*, a 2D array of Strings called *options*, and a 2D array of integers called *optionTargets*, which indicates which scene to go to for each option. The first is a 1D array because there is only one description per scene, but the others are 2D arrays because there may be multiple options and thus optionTargets per scene.

This works perfectly well to store data in this model, but when externalizing the data to JSON we experimented with some alternative structures. In data_v1.json the existing structure is kept, all wrapped in a single JSON object:

```
{
  "descriptions": [
    "You wake up in Code 2 class and don't know what is going on",
    "your eyelids feel so heavy, and you fail to wake up",
    "you feel enlightened by the answer, but still fall asleep"
  ],
  "options": [
    ["try to wake up", "ask a question"],
    ["you sleep"],
    ["struggle to stay awake", "enjoy the sweet surrender of sleep"]
  ],
  "optionTargets": [
    [1, 2],
    [0],
    [1, 0],
  ]
}
```

However given that the sketch uses a Scene class to define an individual scene, we also tried refactoring the data in another form in data_v2.json:

```
{
  "scenes": [
    {
      "description": "You wake up in Code 2 class and don't know what is going on",
      "options": ["try to wake up", "ask a question"],
      "optionTargets": [1, 2],
    },
    {
      "description": "your eyelids feel so heavy, and you fail to wake up",
      "options": ["you sleep"],
      "optionTargets": [0],
    },
    {
      "description": "you feel enlightened by the answer, but still fall asleep",
      "options": ["struggle to stay awake", "enjoy the sweet surrender of sleep"],
      "optionTargets": [1, 0]
    }
  ]
}
```

The idea is that the model of your data is up to you to define - data is just data, you can get it out and interpret it somehow no matter how it's structured. You should do it in a way that makes sense for what you need it for.

## Processing API JSON syntax review:

* {} denotes an object. This will need `JSONObject` in Processing.
* [] denotes an array. This will need `JSONArray` in Processing.
* "" a string, 123 a number, true or false a boolean. Use the appropriate `.getString()` `.getNumber()` `.getBoolean()` methods to get those values out of a `JSONObject` or `JSONArray`.

## Midterm test next week: 

Next week there will be a few short questions to test how comfortable you are with the basic ideas covered so far this semester. 

They are:

* using Terminal, Git, and Github
* creating and using classes, with inheritance
* using external data
* using a variable to represent 'state'

See an example question in w06_02_midtermExample.

## Homework 

As mentioned in class and written on Canvas, the homework for next week is two submit two sketches. The first is the one we began in class - the 'choose your own adventure' code, add additional information to that sketch's data model, and try to externalize the data to a JSON file along with the rest. 

For the second sketch you should develop your own concept that can be represented with a similar kind of external data model and state management. For the text game we had descriptions, options, and option targets. What could you represent with data?