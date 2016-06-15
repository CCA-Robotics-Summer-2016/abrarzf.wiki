I read the serial.print and serial.printIn.
I understand the sirial.print is take many forms and the serial.printIn is carriage return character and a newline character. the difference between the two is print() prints whatever you send in.
println() does the same thing new, only after using println, and have a new line is formed.
But, I still don't know how to write them to Print the average of the readings and Print the maximum of the readings. It confuse me.
Me and Alaa lookup to some people coding to see how thy do it but we couldn't figure out how write it it not the same.

we continue on the code that we start in class.

const int numberOfReadings = 600; int measurements[numberOfReadings] ; const int ldrPin = A0; int average = 0; // the average int maximum = 0; int even = 0;

void setup() { Serial.begin(9600); }

void loop() {

for (int readings = 0; readings < numberOfReadings; readings++) { measurements[readings] = analogRead(ldrPin); delay(1); }

// calculate the average int sum = 0;

for (int readings = 0; readings < numberOfReadings; readings++) { sum = sum + measurements[readings]; }

int average = sum / numberOfReadings;

// what's the difference between print() and println()? //printIn() followed by a carriage return character (ASCII 13, or '\r') and a newline character (ASCII 10, or '\n').

Serial.print("the highest reading is "); Serial.println(measurements[highestReading()]);

int maximum = sum / numberOfReadings;
Serial.print("the highest reading is "); Serial.println(measurements[highestReading()]); }

// return the index of the highest reading // if there are multiple readings return one of them int highestReading() {

int latestHighestReading = 0;

for (int readings = 0; readings < numberOfReadings; readings++) { if (measurements[readings] > measurements[latestHighestReading]) { latestHighestReading = readings; } } return latestHighestReading;


