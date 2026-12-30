# EE-PROJECT-1
code: 
#include <Servo.h>

// ---------------- SENSOR PINS ----------------
#define RED_LED 9
#define GREEN_LED 10
#define BLUE_LED 11
#define LDR A0

// ---------------- SERVOS ----------------
Servo topServo;
Servo bottomServo;

int color = 0;

// ---------------- CALIBRATION DATA ----------------
// Order: Red LED, Green LED, Blue LED
// Yellow readings are provisional.

const float reference[4][3] = {
  {542.1, 283.4, 392.9},  // Red Gems
  {203.6, 488.1, 301.7},  // Green Gems
  {510.0, 561.0, 290.0},  // Yellow Gems
  {126.6, 424.6, 543.2}   // Blue Gems
};

// ---------------- AVERAGE LDR READING ----------------
int readAverage() {
  long total = 0;

  for (int i = 0; i < 30; i++) {
    total += analogRead(LDR);
    delay(5);
  }

  return total / 30;
}

// ---------------- READ ONE COLOUR CHANNEL ----------------
int readChannel(int led) {

  digitalWrite(RED_LED, LOW);
  digitalWrite(GREEN_LED, LOW);
  digitalWrite(BLUE_LED, LOW);

  delay(300);

  int dark = readAverage();

  digitalWrite(led, HIGH);
  delay(300);

  int lit = readAverage();

  digitalWrite(led, LOW);

  return lit - dark;
}

// ---------------- IDENTIFY GEMS COLOUR ----------------
int readColor() {

  int r = readChannel(RED_LED);
  int g = readChannel(GREEN_LED);
  int b = readChannel(BLUE_LED);

  Serial.println("----- SENSOR READINGS -----");

  Serial.print("Red: ");
  Serial.println(r);

  Serial.print("Green: ");
  Serial.println(g);

  Serial.print("Blue: ");
  Serial.println(b);

  float minimumDistance = 999999999.0;
  int detectedColor = 0;

  for (int i = 0; i < 4; i++) {

    float dr = r - reference[i][0];
    float dg = g - reference[i][1];
    float db = b - reference[i][2];

    float distance = dr * dr + dg * dg + db * db;

    if (distance < minimumDistance) {
      minimumDistance = distance;
      detectedColor = i + 1;
    }
  }

  Serial.print("Detected colour: ");

  switch (detectedColor) {

    case 1:
      Serial.println("RED");
      break;

    case 2:
      Serial.println("GREEN");
      break;

    case 3:
      Serial.println("YELLOW");
      break;

    case 4:
      Serial.println("BLUE");
      break;
  }

  Serial.println("---------------------------");

  return detectedColor;
}

// ---------------- SETUP ----------------
void setup() {

  pinMode(RED_LED, OUTPUT);
  pinMode(GREEN_LED, OUTPUT);
  pinMode(BLUE_LED, OUTPUT);

  digitalWrite(RED_LED, LOW);
  digitalWrite(GREEN_LED, LOW);
  digitalWrite(BLUE_LED, LOW);

  topServo.attach(7);
  bottomServo.attach(8);

  Serial.begin(9600);
}

// ---------------- MAIN SORTING PROGRAM ----------------
void loop() {

  topServo.write(115);
  delay(500);

  for (int i = 115; i > 65; i--) {
    topServo.write(i);
    delay(2);
  }

  delay(500);

  color = readColor();

  delay(10);

  switch (color) {

    case 1:
      bottomServo.write(85);
      break;

    case 2:
      bottomServo.write(105);
      break;

    case 3:
      bottomServo.write(125);
      break;

    case 4:
      bottomServo.write(150);
      break;

    case 0:
      break;
  }

  delay(300);

  for (int i = 55; i > 45; i--) {
    topServo.write(i);
    delay(2);
  }

  delay(200);

  for (int i = 45; i < 80; i++) {
    topServo.write(i);
    delay(2);
  }

  color = 0;
}
