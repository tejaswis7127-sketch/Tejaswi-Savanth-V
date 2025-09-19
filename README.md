#include <Arduino.h>
#include <BluetoothSerial.h>
#include <Wire.h>
#include <MPU6050.h>

// ===================== PIN CONFIG ===================== //
#define M1_EN 25
#define M1_IN1 27
#define M1_IN2 14
#define M2_EN 26
#define M2_IN3 12
#define M2_IN4 13

// ===================== GLOBALS ===================== //
BluetoothSerial SerialBT;
MPU6050 mpu;

volatile int targetLeftSpeed = 0, targetRightSpeed = 0;
volatile int currentLeftSpeed = 0, currentRightSpeed = 0;

bool autonomousMode = false;
unsigned long lastBTTime = 0;

// ===================== MOTOR CONTROL ===================== //
void setMotorPins(bool leftForward, bool rightForward) {
  digitalWrite(M1_IN1, leftForward);
  digitalWrite(M1_IN2, !leftForward);
  digitalWrite(M2_IN3, rightForward);
  digitalWrite(M2_IN4, !rightForward);
}

void motorWrite(int left, int right) {
  bool leftForward = left >= 0;
  bool rightForward = right >= 0;
  setMotorPins(leftForward, rightForward);

  analogWrite(M1_EN, constrain(abs(left), 0, 255));
  analogWrite(M2_EN, constrain(abs(right), 0, 255));
}

void rampMotors() {
  int l = targetLeftSpeed;
  int r = targetRightSpeed;

  if (currentLeftSpeed < l) currentLeftSpeed += 5;
  else if (currentLeftSpeed > l) currentLeftSpeed -= 5;

  if (currentRightSpeed < r) currentRightSpeed += 5;
  else if (currentRightSpeed > r) currentRightSpeed -= 5;

  motorWrite(currentLeftSpeed, currentRightSpeed);
}

// ===================== BLUETOOTH ===================== //
void handleBluetooth() {
  if (SerialBT.available()) {
    char cmd = SerialBT.read();
    lastBTTime = millis();

    switch (cmd) {
      case 'F': targetLeftSpeed = 150; targetRightSpeed = 150; break;
      case 'B': targetLeftSpeed = -150; targetRightSpeed = -150; break;
      case 'L': targetLeftSpeed = -100; targetRightSpeed = 100; break;
      case 'R': targetLeftSpeed = 100; targetRightSpeed = -100; break;
      case 'S': targetLeftSpeed = 0; targetRightSpeed = 0; break;
      case 'A': autonomousMode = !autonomousMode; break;
      default: break;
    }
  }
}

// ===================== SETUP ===================== //
void setup() {
  Serial.begin(115200);
  SerialBT.begin("ESP32_RoboCar");

  pinMode(M1_IN1, OUTPUT);
  pinMode(M1_IN2, OUTPUT);
  pinMode(M2_IN3, OUTPUT);
  pinMode(M2_IN4, OUTPUT);
  pinMode(M1_EN, OUTPUT);
  pinMode(M2_EN, OUTPUT);

  Wire.begin();
  mpu.initialize();
  delay(500);
}

// ===================== LOOP ===================== //
void loop() {
  handleBluetooth();

  if (millis() - lastBTTime > 3000) {
    // Failsafe
    targetLeftSpeed = 0;
    targetRightSpeed = 0;
  }

  if (autonomousMode) {
    // TODO: Add autonomous logic here
  }

  rampMotors();
  delay(20);
}
