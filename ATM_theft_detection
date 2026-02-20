#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>
#include <Servo.h>

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64
Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, -1);

const int theftSensorPin = 2;    // Theft detection button
const int lockServoPin = 9;      // Servo controlling door lock (LED can replace servo)

Servo doorLock;

bool theftDetected = false;

void setup() {
  pinMode(theftSensorPin, INPUT_PULLUP);
  Serial.begin(9600);

  doorLock.attach(lockServoPin);
  doorLock.write(0);  // Door unlocked

  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    Serial.println("OLED init failed");
    while (1);
  }

  display.clearDisplay();
  display.setTextSize(2);
  display.setTextColor(SSD1306_WHITE);
  display.setCursor(0,0);
  display.println("ATM Ready");
  display.display();
}

void loop() {
  if (digitalRead(theftSensorPin) == LOW && !theftDetected) {
    theftDetected = true;

    // Lock the door
    doorLock.write(90);

    // Display alert
    display.clearDisplay();
    display.setCursor(0,0);
    display.println("THEFT ALERT!");
    display.println("Door Locked");
    display.display();

    // Send alert to police (simulate SMS)
    Serial.println("SMS to Police: Theft detected at ATM location! Immediate action required.");
  }

  delay(100);
}
