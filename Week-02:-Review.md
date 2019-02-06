## Topics: 

* homework review
* constant variables with `final`
* markdown - [reference](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)
* ~~.gitignore~~
* programming review
* processing api review
* structuring a project
* pair programming
* ~~inheritance/polymorphism~~

## DTStudy

A reminder - [DT Study](https://www.notion.so/DT-STUDY-b82362e94b6e4b13817b7748705dc143) is your first resource for supplementing class time. You can meet with a tutor every day if you choose - this is a *super* valuable opportunity to work through things you're having difficulty with one on one with someone. We have limited class time every week and so its up to you to pursue help when you need it. 

Having trouble with the homework last week or receiving a comment from me about an incorrect Git/Github setup should be red flags to you, and a sign that you should begin prioritizing one on one time in DT Study now. 

## Programming Review

* Storing information
  * variables - int, float, boolean, string
  * classes, objects - contain member variables (fields) and functions (methods)
  * collections - arrays, multi-dimensional arrays, arraylists
* Running operations
  * functions
  * functions with arguments
  * functions returning values
* Looping
  * repetition with for loops, while loops, and more
* Branching
  * conditional logic
  * if/else/else if statements 
  * switch statements

If you were having trouble with the review of functions, objects, and arrays, review these playlists: 

* [functions](https://www.youtube.com/watch?v=XCu7JSkgl04&list=PLRqwX-V7Uu6ajGB2OI3hl5DZsD1Fw1WzR)
* [object oriented programming](https://www.youtube.com/watch?v=YcbcfkLzgvs&list=PLRqwX-V7Uu6bb7z2IJaTlzwzIg_5yvL4i)
* [arrays](https://www.youtube.com/watch?v=NptnmWvkbTw&list=PLRqwX-V7Uu6bO9RKxHObluh-aPgrrvb4a)

## Reading

Please read chapters 4-7 of CODE by Charles Petzold, and comment on the Canvas discussion board for the chapters. The readings are located in the Files section of the Canvas page for the class.

## Code

**In your Week_02 folder on Github, you should submit two Processing sketches**. For the first, refer to the completed example that we covered at the beginning of class in my Week_02 folder [here](https://github.com/whoisbma/Code_2_SP19/tree/master/Week_02/w02_2_2dArrays). **Convert this sketch to use a custom class instead of the multiple 2d arrays we used**. This class would define an object that has:

* a position
* a color
* a boolean to determine if it is active or not

Instead of having multiple 2d arrays to refer to, this way we could have a single 2d array of 'cell' objects or whatever you choose to call it, and they would all maintain their own data and state.

Also note that there is an additional example I've provided with a snow particle effect from Courtney's section. Take a look if you need a refresher on objects with arraylists.

For the second, **complete your version of Breakout that you started in class**. The functionality doesn't have to be perfect, but I should be able to see the effort that you put into it. We'll be building on this assignment for next week so give it your best effort. These are the goals you should aim to hit, in order:

1. Create a ball that bounces off the edge of the screen
2. If you didn't already, use a custom class for the ball
3. Create a paddle that moves with keyboard input
4. Same as the ball, the paddle should be made with a class
5. Create a grid of blocks, again ideally with a class
6. Make the ball bounce off the paddle
7. Make the ball bounce off the bricks
8. Make the bricks disappear when the ball touches them

![](https://github.com/whoisbma/Code_2_SP19/blob/master/Week_02/assets/breakout.gif?raw=true)

I'll consider the last couple of goals extra credit. Beyond that, anything you decide to add is up to you.

Please remember that I won't accept any homework that isn't submitted properly with git and Github. Remember that manually uploading files with the Github website is not going to work for this class. If you're having trouble with this topic, definitely book some time with DT Study ASAP!