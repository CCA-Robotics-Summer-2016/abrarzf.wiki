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


**From the reading:**

 the most common sensors with code examples and wiring diagrams.

Force sensitive resistor - Used to detect physical pressure such as pinching, squeezing, pushing, brushing
Photocells - Used to detect light/dark, breakbeams, simple object detection
Temperature - Used to determine environmental temperature
Tilt sensors - Used to detect motion/vibration and orientation.
PIR sensors - Used to detect motion activity such as animals or people
Thermocouple - Used for temperature measurements, usually those above 150°C
IR receivers - Used to detect IR signals from remote controls


Photocells: I think this kind of sensor is in the iphone and it is work when some one is call us.
PIR sensors : I have seen thisz kind of sensor resiliently in one of the smart screen. when ever I came near to it, the screen change. 


I have choose from the website to learn more about :  
1.TMP36 - Analog Temperature sensor - TMP36
2. Photo Transistor Light Sensor