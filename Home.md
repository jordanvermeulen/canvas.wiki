covid 19 attacker

-covid virous will attempt to avoid the vaccine syringes with the aim of trying to go the furthest therefore infecting the most people
insert covid 19 ad theme for when dr bloomfield is input
will have the score as amount of cases and once the score has reached a checkpoint dr ashley bloomfield will make an announcement
**variables**

-var playerXpos = num;

var playerYpos = num;

var playerXspeed = num;

var playerYspeed = num;

var PLAYER_SIZE = num;
-what vars, constants and functions needed
**functions**


-function virus jump

function needle move

 -function needle touch = end game


function touch edge = end game


function keep score = +1/5 secs


-covidYpos increase = spacebar

**Events**
keydown// runs keypressed function

**PLayer move**

if keypressed == true

then change player ypos

**makeDefender(barriers/ levels)**

create barriers and push into screen from right to left

List of variables you will need (copy paste from your code but simplify = no numbers written in) 

 

Variables  

playerXpos, playerYpos, playerSize(Const) 

playerXspeed, playerYspeed 

 

gameRun = true // this is for running game and game over 

 

Array  

Enemies (hold multiple objects for enemy info) 

 

Object  

enemy 

Enemy variables 

 

enemyXpos,enemyYpos, 

enemySize,enemyXspeed 

,enemyYspeed 

 

Events 

Keydown // runs keyPressed function  

Keyup // runs keyPressed function 

 

Functions  

Mainloop // runs 60times per second basic runs game 

//if gameRun == true then run all functions inside it 

 

// if gameRun is false then display endgame score and username 

 

playerMove 

// if keypressed == true (eg left_key) 

Then change playerXpos by playerXspeed 

// same applies for vertrical movement by playerYpos and player Yspeed changes needed 

 

makeEnemy 

// get all enemy variables 

// create enemy object that holds variables 

// push enemy object into enemies array 

  

drawEnemies 

//forEach loop through enemies array and draw using colorRect function 

 

moveEnemies  

//forEach loop through enemies array moving changing x and y pos 

// if enemy is out of bottom edge of canvas then move back to top and move down the screen again  

// if touching player then set gamerun to false 

 

 

colorRect 

// draws rectangle gets x,y,w,h, color  
