I am going to use p5js as the application framework to demonstrate the Turtle Graphics (TG) library. I strongly recommend that you use the [p5js Web Editor](https://editor.p5js.org/) (WebEd)as your initial programming environment. It is easy to create an account and you can copy my TG examples and experiment with them to enhance your learning experience. Later you might use the Processing IDE or Visual Studio Code (VSC) but for now WebEd is a good starting point.

Before starting
* download the library `tg.min.js`
* create an account at p5js Web Editor

## Working with the p5js Web Editor
1. Open a new sketch.
2. In the files pane upload the library file `tg.min.js`
3. Edit the html file so it looks like this
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/p5.js/1.11.1/p5.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/p5.js/1.11.1/addons/p5.sound.min.js"></script>
    <link rel="stylesheet" type="text/css" href="style.css">
    <meta charset="utf-8" />
    
    <script src="tg.min.js"></script>
    <script src="sketch.js"></script>
  </head>
  <body>
    <main>
    </main>
    
  </body>
</html>
```
4. In the `sketch.js` file add the following code.
```javascript
// Define the size of the Aapplication canvas and the turtle graphic
const CVS_WIDTH = 340, CVS_HEIGHT = 400;
const TG_WIDTH = 300, TG_HEIGHT = 300;
// Define the display position that corresponds to the center of the turtle graphic
let cx = 170, cy = 170;
// The turtle will be created in setup()
let turtle;
// Get a reference to the canvas's 2D drawing context in setup
let dc;
// ==========================================================================
// Add variables specific to this sketch

function setup() {
  createCanvas(CVS_WIDTH, CVS_HEIGHT);
  cursor(CROSS);
  dc = drawingContext;
  turtle = TG.getTurtle(TG_WIDTH, TG_HEIGHT);
  initTurtle(turtle);
}

// Add tasks for this turtle to perform - then start it going
function initTurtle(t) {
  
}

function draw() {
  background("skyblue");
  drawTGframe();
  turtle.draw(dc, cx, cy);
  drawLegend();
}

// Draw a picture frame to display the turtle graphic
function drawTGframe() {
  push();
  fill(255);
  stroke(0);
  strokeWeight(3);
  rectMode(CENTER);
  rect(cx, cy, TG_WIDTH, TG_HEIGHT);
  pop();
}

// Draw a legend stating any keyboard interactions
function drawLegend() {
  push();
  textSize(16);
  textAlign(CENTER, CENTER);
  fill(0);
  noStroke();
  rectMode(CORNER);
  translate(0, cy + 10 + TG_HEIGHT / 2);
  text("CONTROL KEYS", 0, 0, width, 20);
  text("[B] Pause  ::  [N] Restart animation", 0, 20, width, 20);
  pop();
}

// Keyboard interactions
function keyTyped() {
  switch (key) {
    case "n":
      turtle.start();
      break;
    case "b":
      turtle.stop();
      break;
  }
}
```
This sketch simple creates a turtle and displays the turtle graphic. The graphic is blank except for the turtle cursor just sitting in the center  waiting until we ask it to do something. If you run this program it should look like this -

![Screenshot 2025-01-30 at 11 09 13](https://github.com/user-attachments/assets/66f08a7e-b10f-428f-98ad-3a75ccfc8c18)

## Alternative method.
In WebEd it is possible to save copies of sketches created by others into your account. The starter sketch detailed above can be found [here](https://editor.p5js.org/quark-js/sketches/hGyaYug2O). Simply save a copy to your account when you want to start a new sketch to experiment with.

## What next?
The next step is to ask the turtle to perform some tasks.




