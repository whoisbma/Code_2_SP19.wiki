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

## JSON syntax review:

* {} denotes an object. This will need JSONObject.
* [] denotes an array. This will need JSONArray.
* "" obviously a string, 123 a number, true or false a boolean. Use the appropriate .getString() .getNumber() .getBoolean() methods to get those values out of a JSONObject or JSONArray.

##


## Midterm Exam next week: 