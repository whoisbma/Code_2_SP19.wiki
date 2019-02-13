## Topics:

* homework review, making a grid of objects
* keeping information and behavior separate with variables
* using classes to package information and behavior
* using a class to represent a non-visual object
* using .gitignore files
* inheritance - classes can 'inherit' features from a parent
* polymorphism - children classes of a common parent can be used together
* object-oriented programming vs. component programming patterns

## .gitignore files:

.gitignore files tell your git repository if there are files that should be ignored when committing any changes. Github.com offers to create one from a template for you when you create a new repository, or you can create your own by running the terminal command `touch .gitignore` inside your repo.

The example we made in class did three things - ignored a specific filename, ignored any file with a .png extension, and ignored any files inside a specifically named directory:

```
thisfilewillbeignored.txt
*.png
Builds/
```

Use .gitignore files if there are any large files in your repo that you don't need to commit changes to, like video documentation or builds. 

## Using classes vs. other ways to store data

We practiced writing classes a number of ways, converting from a non-class approach.

Classes are abstractions created for you, the programmer. There is basically no difference to the computer whether or not you wrap your data and behavior in a class or not - but it is a powerful tool for us to think about constructing programs that do complex things. 

Whenever you create a class, ask yourself some questions: what does this class represent? What information does it need to have? What does it need to do? If you can't answer these questions, take a step back and think about what you're trying to do with your overall program and what data the overall program needs, then think about any abstractions that could save you time or make sense for you as you write it.

## Reading:

Please read Chapters 8 and 9 of CODE by Charles Petzold, and comment on the Canvas discussion board for the chapters. The readings are located in the Files section of the Canvas page for the class. 

This will be the furthest we read in CODE before moving onto a new reading, but I strongly recommend reading the entire book.

## Code: 

There are several examples in this repo's Week_03 directory. Use them for reference.

***w03_1_objectArray*** - the "Vert" class we created. We create a single dimensional array to store them, as we intend to draw them in a line.

***w03_2_object2DArray*** - the homework, creating the color grid using a class for each grid cell. We use a 2D array to store the objects, since we're organizing them in a grid form.

***w03_3_inheritance*** - the inheritance example from class. We create a `Shape` parent object that both `Square` and `Circle` inherit from. Both of them have their own display methods, but call the parent's constructor with `super()`.

***w03_4_noDrawObjects*** - the color grid example from before, but this time we use an invisible ball object to change the color of the color cells. Notice that the ball object is the same as any ball class we've created in class before, but it doesn't draw anything to the screen. Instead, each color cell looks for the ball's position to determine whether or not to change colors.

***w03_5_brickBreaker*** - the full brick breaker example from the homework.