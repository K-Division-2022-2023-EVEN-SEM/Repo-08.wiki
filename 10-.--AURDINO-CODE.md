// Motor A connections |   |   |  
-- | -- | -- | --
const int motorAPin1 = 2; |   |   |  
const int motorAPin2 = 3; |   |   |  
const int motorASpeedPin = 9; |   |   |  
  |   |   |  
// Motor B connections |   |   |  
const int motorBPin1 = 4; |   |   |  
const int motorBPin2 = 5; |   |   |  
const int motorBSpeedPin = 10; |   |   |  
  |   |   |  
// Enable pin for Motor A |   |   |  
const int motorA_EN = 6; |   |   |  
// Input 1 for Motor A |   |   |  
const int motorA_1 = 7; |   |   |  
// Input 2 for Motor A |   |   |  
const int motorA_2 = 8; |   |   |  
  |   |   |  
// Enable pin for Motor B |   |   |  
const int motorB_EN = 11; |   |   |  
// Input 1 for Motor B |   |   |  
const int motorB_1 = 12; |   |   |  
// Input 2 for Motor B |   |   |  
const int motorB_2 = 13; |   |   |  
  |   |   |  
void setup() { |   |   |  
// Set the motor control pins as outputs |   |   |  
pinMode(motorAPin1, OUTPUT); |   |   |  
pinMode(motorAPin2, OUTPUT); |   |   |  
pinMode(motorASpeedPin, OUTPUT); |   |   |  
pinMode(motorBPin1, OUTPUT); |   |   |  
pinMode(motorBPin2, OUTPUT); |   |   |  
pinMode(motorBSpeedPin, OUTPUT); |   |   |  
pinMode(motorA_EN, OUTPUT); |   |   |  
pinMode(motorA_1, OUTPUT); |   |   |  
pinMode(motorA_2, OUTPUT); |   |   |  
pinMode(motorB_EN, OUTPUT); |   |   |  
pinMode(motorB_1, OUTPUT); |   |   |  
pinMode(motorB_2, OUTPUT); |   |   |  
  |   |   |  
// Set motor enable pins to HIGH to enable the motors |   |   |  
digitalWrite(motorA_EN, HIGH); |   |   |  
digitalWrite(motorB_EN, HIGH); |   |   |  
} |   |   |  
  |   |   |  
void loop() { |   |   |  
// Move both motors clockwise at maximum speed |   |   |  
motorAClockwise(255); // 255 is maximum speed (0 to 255) |   |   |  
motorBClockwise(255); // 255 is maximum speed (0 to 255) |   |   |  
delay(2000); // Move clockwise for 2 seconds |   |   |  
  |   |   |  
// Stop both motors for a short duration |   |   |  
motorStop(); |   |   |  
delay(1000); |   |   |  
  |   |   |  
// Move both motors counterclockwise at slower speed |   |   |  
motorACounterclockwise(150); // 150 is a slower speed |   |   |  
motorBCounterclockwise(150); // 150 is a slower speed |   |   |  
delay(2000); // Move counterclockwise for 2 seconds |   |   |  
  |   |   |  
// Stop both motors again |   |   |  
motorStop(); |   |   |  
delay(1000); |   |   |  
// Move Motor A forward |   |   |  
motorAFwd(); |   |   |  
delay(2000); // Wait for 2 seconds |   |   |  
  |   |   |  
// Stop Motor A |   |   |  
motorAStop(); |   |   |  
delay(1000); // Wait for 1 second |   |   |  
  |   |   |  
// Move Motor B forward |   |   |  
motorBFwd(); |   |   |  
delay(2000); // Wait for 2 seconds |   |   |  
  |   |   |  
// Stop Motor B |   |   |  
motorBStop(); |   |   |  
delay(1000); // Wait for 1 second |   |   |  
  |   |   |  
// Move Motor A backward |   |   |  
motorABack(); |   |   |  
delay(2000); // Wait for 2 seconds |   |   |  
  |   |   |  
// Stop Motor A |   |   |  
motorAStop(); |   |   |  
delay(1000); // Wait for 1 second |   |   |  
  |   |   |  
// Move Motor B backward |   |   |  
motorBBack(); |   |   |  
delay(2000); // Wait for 2 seconds |   |   |  
  |   |   |  
// Stop Motor B |   |   |  
motorBStop(); |   |   |  
delay(1000); // Wait for 1 second |   |   |  
} |   |   |  
  |   |   |  
void motorAClockwise(int speed) { |   |   |  
digitalWrite(motorA_1, HIGH); |   |   |  
digitalWrite(motorA_2, LOW); |   |   |  
analogWrite(motorASpeedPin, speed); |   |   |  
} |   |   |  
  |   |   |  
void motorACounterclockwise(int speed) { |   |   |  
digitalWrite(motorA_1, LOW); |   |   |  
digitalWrite(motorA_2, HIGH); |   |   |  
analogWrite(motorASpeedPin, speed); |   |   |  
} |   |   |  
  |   |   |  
void motorBClockwise(int speed) { |   |   |  
digitalWrite(motorB_1, HIGH); |   |   |  
digitalWrite(motorB_2, LOW); |   |   |  
analogWrite(motorBSpeedPin, speed); |   |   |  
} |   |   |  
  |   |   |  
void motorBCounterclockwise(int speed) { |   |   |  
digitalWrite(motorB_1, LOW); |   |   |  
digitalWrite(motorB_2, HIGH); |   |   |  
analogWrite(motorBSpeedPin, speed); |   |   |  
} |   |   |  
  |   |   |  
void motorAFwd() { |   |   |  
digitalWrite(motorA_1, HIGH); |   |   |  
digitalWrite(motorA_2, LOW); |   |   |  
} |   |   |  
  |   |   |  
void motorAStop() { |   |   |  
digitalWrite(motorA_1, LOW); |   |   |  
digitalWrite(motorA_2, LOW); |   |   |  
} |   |   |  
  |   |   |  
void motorBFwd() { |   |   |  
digitalWrite(motorB_1, HIGH); |   |   |  
digitalWrite(motorB_2, LOW); |   |   |  
} |   |   |  
  |   |   |  
void motorBStop() { |   |   |  
digitalWrite(motorB_1, LOW); |   |   |  
digitalWrite(motorB_2, LOW); |   |   |  
} |   |   |  
  |   |   |  
void motorABack() { |   |   |  
digitalWrite(motorA_1, LOW); |   |   |  
digitalWrite(motorA_2, HIGH); |   |   |  
} |   |   |  
  |   |   |  
void motorBBack() { |   |   |  
digitalWrite(motorB_1, LOW); |   |   |  
digitalWrite(motorB_2, HIGH); |   |   |  
} |   |   |  
  |   |   |  
void motorStop() { |   |   |  
motorAStop(); |   |   |  
motorBStop(); |   |   |  
} |   |   |  
  |   |   |  
  |   |   |  

