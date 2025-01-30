## Creating a simple turtle graphic

To draw a graphic we simply add **_tasks_** for the turtle to perform. If you using the skeleton sketch they are added here
```javascript
        // Add tasks for this turtle to perform - then start it going
        function initTurtle(t) {
        }
```

We are going to add tasks to create a red balloon on a string, like this

![Screenshot 2025-01-30 at 12 53 29](https://github.com/user-attachments/assets/72b249b7-242d-423c-be16-7e90116ef985)

```javascript
// Add tasks for this turtle to perform - then start it going
function initTurtle(t) {
  t.xy(0, 140)             // move the turtle to the bottom of the string
      .left(90)            // turn 90 degs lleft (now facing up)
      .pensize(2.5)        // string thickness
      .forward(100)        // draw the string
      .pensize(1.2)        // change line width
      .right(90)           // turn right 90 degs
      .pencolor('red')
      .fillcolor('pink')   // balloon colors
      .begin_fill()        // remember the main balloon shape
      .circle(70, 360, LT) // draw the main balloon edge
      .end_fill()          // fill the main ballon shape
      .begin_fill()        // remember the balloon blow-hole
      .right(60).forward(15)
      .right(120).forward(15)
      .right(120).forward(15)
      .end_fill()          // fill the balloon blow-hole
      .hideturtle()        // make the cursor invisible
      .start();            // start the turtle performing the tasks
}
```

If we replace the `circle(...)` task with these three lines
```javascript
      .oval(50, 80, 90, LT) // draw the main balloon edge
      .circle(50, 180, LT) 
      .oval(80, 50,90, LT) 
```

we get a more realistic shape for our balloon -
![Screenshot 2025-01-30 at 14 21 29](https://github.com/user-attachments/assets/d8c470d9-bb98-4413-8310-47577f53efb2)

These examples and any other I create with this library can be found [here](https://editor.p5js.org/quark-js/collections/oE91nQe3H) of p5js Web Editor.