**Final Report..**

Monday June 27

I write the plan for my robot:

  - first the servo motor sweep and take the measure
    - go right to the average that more than 60 cm for a short while delay ( 2000 )
  - take the measure
        If the distance is more than 40 cm
        goforword for a short while delay ( 2000 )
        else If the distance is less than 40 cm,
        go backwards (reverse) for a short while delay ( 2000 )
  - go left for a short while delay ( 2000 )

then I write the code and this the error that I have I learn from it I under stand the servo and when I should write the array how we can know from where is the error what I should chick first.


***

first error in my code 

** Servo myServo;**

It say 
**'Servo' dose not name a type**
- I didn't include the servo Library

another error  
**   if (distance > 60 ) { **

It say 
**'distance' was not declared in this scope**
- I figure out what is wrong the distance was Clare just in the function not in the loop I shouldn't write the distance I write the average and it still declare as I write down after that I figure that I should write the array not the return average.

 if (average > 10)  {
    goForward (2000);
  }
 it say 'average' was not declared in this scope
here is the code that return it to average:
int averageTheseTen ( int startHere ) {
  int sum = 0;
  int validMeasurements = 10;
  int average;
  for (int degree = startHere; degree < startHere + 10; degree ++) {
    if (-1 == measurements[degree] ) {
      // skip this measuremnt
      validMeasurements--;
    } else {
      sum = sum + measurements[degree];
    }
  }
  average = sum / validMeasurements;
    return average;
}
- we have to write the array not the average because the average in the function is not clear.

***

this is my code here that done compiling but it didn't work in my robot it just turn the servo and take the measurements. I do the serial print to see what is reading it was reading all my code that I did. I didn't know where is the wrong.

https://github.com/CCA-Robotics-Summer-2016/abrarzf/blob/master/robot%20code

***

- first thing we chick the wire and the how we write the function 
then change the speed from 100 to 200
// Set the speed to 100, which is pretty slow
  analogWrite (enable1, 100);
  analogWrite (enable2, 100);

- second we chick the buttery and the buttery was dead after I change it it is work  

**after that I change the speed, the delay try different thing to see how is the robot will move and what will be the best. I also add blink function to.**
the robot blink every times taking measurement.

https://github.com/CCA-Robotics-Summer-2016/abrarzf/blob/master/final%20robot%20code

**this is video for my robot**
https://www.youtube.com/watch?v=CT9MopBq1lk&feature=em-upload_owner