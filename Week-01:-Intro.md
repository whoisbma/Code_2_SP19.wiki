## Class Topics:

* What's a terminal, what's an OS, what's a computer
* Modern computers, GUIs, history
* Why is using the terminal important for us
* Local git review
* Git on remotes (i.e. Github.com)

### Class Syllabus

[https://docs.google.com/document/d/1SFDGy0x-xjnjG8WofHOZ4HY1pVq0Go6n3Zxj3XxMPrs/edit?usp=sharing](https://docs.google.com/document/d/1SFDGy0x-xjnjG8WofHOZ4HY1pVq0Go6n3Zxj3XxMPrs/edit?usp=sharing)

### Terminal, Git, Github

Using the terminal, git, and github.com comfortably is a requirement for this course. If you are uncomfortable with it, ensure that you get comfortable with it ASAP! 

For terminal usage, make sure you know how to use `cd` `pwd` `.` `..` `ls` `less` `mkdir` `touch` `rm` and `rmdir`.

For git, remember the holy trinity of `add` `commit` `push`. Don't forget `-m "message` on your commits. If you . do and find yourself in the strange land of Vim's terminal text editor, type `:wq` and press enter, then try again. 

* [Command line primer](https://lifehacker.com/a-command-line-primer-for-beginners-5633909) (has more advanced stuff than we covered)
* [Git/github guide slides](https://docs.google.com/presentation/d/1JFfe_xU1pyP3_8GZtQXDpS0sqeOf_m8w23NU1K_4my8/edit#slide=id.g338d9b5a31_0_0) (from another instructor)
* [Git simple guide](http://rogerdudler.github.io/git-guide/)

For next week, ensure you have created your Code 2 repo, with the following structure as discussed in class:

```
CODE2_yourgithubaccountname
  ├── Week1
  ├── Week2
  ├── Week3
  |   ├── HW1
  |   └── H2
  ├── Week4
 etc.
```

### P5.js

If you were disappointed that this class will not be covering P5.js after all, I apologize! This was a relatively late decision that was made collectively by the Code instructors back in December which was well past registration for the spring semester.

However - I will accept P5.js work for every assignment in this class if you choose to submit it in P5.js instead of in Processing. In fact, due to the extra effort this requires, I will consider offering extra credit. We can't afford the time to teach it specifically, especially with all the web related considerations, but I very much encourage you to pursue it on your own if learning P5.JS is a goal for you. P5.js is an implementation of Processing in Javascript, which means that sketches can be run in the browser. Because it's an implementation of the Processing API, much of the basics are the same or very similar. I suggest NOT using the web editor that P5.js offers on their website and instead learning to use a conventional text editor (see below) and simple server like `python -m SimpleHTTPServer`.

* [P5.js](https://p5js.org/) - P5.js website, with tutorials and guides
* [Processing Transition](https://github.com/processing/p5.js/wiki/Processing-transition) - guide on transitioning from Processing to P5.js
* [VS Code](https://code.visualstudio.com/) - a very popular text editor
* [Sublime Text](https://www.sublimetext.com/) - my preferred text editor

### Reading

For next week, **read chapters 1-3 of CODE by Charles Petzold**, found in the Reading folder in the Files page on the class Canvas.

For the class discussion, find the discussion board labeled CODE Ch 1-3 in the Discussion section on canvas. For this and every other reading, post a short response to the reading.

### Code 

### Question 1. 
Set up an "interface" that display a string of text from a string array.
![](https://github.com/snavc270/code2_spr2019/blob/master/WEEK1/question1.gif "")

Psuedocode: 
1. Set up string array 
2. Set up displayText function 
3. Draw 4 circles to the canvas 
4. Store circle postions in a postion array 
5. Calculate distance between the mouse and your circles 
6. Use a conditional to check if distance is withing the area of the circle, then change the index position in the string array 




### Question 2. 
Use the map function to map the background gradient to the X and Y mouse positions. 

![](https://github.com/snavc270/code1_Fall2018/blob/master/MIDTERM_2/question8.gif?raw=true "")




### Question 3. 
Set up a 2 dimentional array of rectangles. Change color (only one time!) of an individual square from white to a random color. 
![](https://github.com/snavc270/code2_spr2019/blob/master/WEEK1/question3.gif "")

HINT you'll need a boolean array 




### Question 4. 
Use trig functions to oscillate an ellipse horizontally, then change to vertically whenever it is clicked on. 

![](https://github.com/snavc270/code2_spr2019/blob/master/WEEK1/question4.gif "")




### Homework 

2. Finish review problems 
3. Select one topic that you were struggling with (i.e. map function, 2D arrays, etc.)
	a. Research documentation 
	b. Write a sketch (from scratch) incorporating this topic
4. Push changes to your repository 
5. Paste link your week1 homework folder to our class wiki page  