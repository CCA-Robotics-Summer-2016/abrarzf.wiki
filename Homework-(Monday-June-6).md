**what happen when I use one motor. **
It didn't work I check all my weir and I the program and still don't know the problems. I check it with Monitor in the Lab and we didn't figure out the problem.

_here the code that I use for the one motor_
// The "const" keyword prevents these variables from changing
// Control pins for the left half of the H-bridge
// I would add the word "left" or "right to the variable
// names but I want to use exactly the same names that are on
// the schematics
const int enable1 = 6; // PWM pin for speed control
const int in1 = 4;
const int in2 = 2;
 
// light sensors
const int leftLDR = A0;
const int rightLDR = A1;
 
void setup () {
  pinMode( enable1, OUTPUT);
  pinMode( in1, OUTPUT);
  pinMode( in2, OUTPUT);
 
  Serial.begin(9600);
  analogWrite (enable1, 200);
}
 
void loop () {
 
  if (analogRead (leftLDR) > analogRead (rightLDR) ) {
    // Left motor reverse
    digitalWrite (in1, LOW);
    digitalWrite (in2, HIGH);
 
  } else {
    // Left motor forward
    digitalWrite (in1, HIGH);
    digitalWrite (in2, LOW);
  }
}


**what happen when I add Second motor.**
I add the second motor it is work. the Arduino and Arduino HC-SR04 distance sensor it can almost see the different because the buttery was almost died. when I put a new Buttery it's work foreword and when I put my hand it go backward. 

**Here is my short video of the robot responding to light** 
https://www.youtube.com/watch?v=_86nzYr_Rx8

