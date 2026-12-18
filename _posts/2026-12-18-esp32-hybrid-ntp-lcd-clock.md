---
layout: post
title: "Building a Gesture-Controlled Hybrid NTP LCD Clock on Wemos D1 R32"
date: 2026-12-18
tags: [esp32, wemos-d1-r32, arduino, lcd, ntp, hardware]
---

What started as a straightforward Wi-Fi NTP clock on a **Wemos D1 R32 (ESP32)** evolved into a touchless, menu-driven desk clock. Instead of relying on tactile pushbuttons, the final design uses an ultrasonic sensor to detect hand waves for menu navigation, a potentiometer to adjust values and `YES`/`NO` prompts, and inactivity timeouts to commit changes automatically.

### Hardware & Wiring

The project pairs Wi-Fi time synchronization with local sensor-driven overrides on an Arduino-form-factor ESP32 board:

- **Microcontroller:** Wemos D1 R32 (configured as ESP32 Dev Module in Arduino IDE)
- **16×2 I2C LCD (`0x27` or `0x3F`):** `VCC` to `5V`, `GND` to `GND`, `SDA` to `IO21`, `SCL` to `IO22`
- **Ultrasonic Sensor (HC-SR04):** `VCC` to `5V`, `GND` to `GND`, `TRIG` to `GPIO 5`, `ECHO` to `GPIO 18` (triggering on hand presence within ~12 cm)
- **Potentiometer:** Left pin to `3.3V`, right pin to `GND`, wiper to `GPIO 34` (ADC1, 12-bit `0–4095` resolution, remaining usable alongside active Wi-Fi)
- **Required Libraries:** `WiFi.h`, `WiFiUdp.h`, `NTPClient.h` (`pool.ntp.org`), and `LiquidCrystal_I2C.h`

### State Machine & Navigation Flow

The final firmware implements a branching state machine (`CLOCK_DISPLAY`, `SET_TZ`, `ASK_MANUAL`, `SET_HOUR`, `SET_MINUTE`, `SET_AMPM`, `ASK_NTP`) backed by a 5-second inactivity timeout:

- **Boot & Initial Sync:** Connects to Wi-Fi with a bounded retry loop and performs an initial NTP sync using `UTC+4` (`14400` seconds for Gulf Standard Time / Muscat) as the default offset.
- **Wave 1 (`SET_TZ`):** Enters configuration mode and maps the potentiometer across UTC offsets so you can change the time zone on the fly.
- **Wave 2 (`ASK_MANUAL`):** Prompts whether to enter manual setup (`YES` or `NO`). Leaving it on `NO` (and waving or letting the 5-second timer expire) saves and syncs NTP for the selected time zone.
- **Waves 3–5 (`SET_HOUR` → `SET_MINUTE` → `SET_AMPM`):** When `YES` is selected, lets you dial in the 12-hour value, minutes (`0–59`), and `AM`/`PM` state.
- **Wave 6 (`ASK_NTP`):** Provides a final confirmation screen so you can either overwrite your manual time with NTP (`YES`) or keep your custom manual clock (`NO`).

### Complete Firmware Code

```cpp
#include <WiFi.h>
#include <NTPClient.h>
#include <WiFiUdp.h>
#include <LiquidCrystal_I2C.h>

// Wi-Fi Credentials
const char* ssid = "YOUR_WIFI_SSID";
const char* password = "YOUR_WIFI_PASSWORD";

// Pin Definitions
const int TRIG_PIN = 5;
const int ECHO_PIN = 18;
const int POT_PIN  = 34;

// LCD & NTP Setup
LiquidCrystal_I2C lcd(0x27, 16, 2);
WiFiUDP ntpUDP;
NTPClient timeClient(ntpUDP, "pool.ntp.org", 0);

// Clock & Menu State
int currentHour = 12;
int currentMinute = 0;
int currentSecond = 0;
bool isPM = false;
int timeZoneOffset = 4; // Default: UTC+4
unsigned long lastClockTick = 0;

enum MenuState {
  CLOCK_DISPLAY,
  SET_TZ,
  ASK_MANUAL,
  SET_HOUR,
  SET_MINUTE,
  SET_AMPM,
  ASK_NTP
};

MenuState currentState = CLOCK_DISPLAY;
unsigned long lastInteractionTime = 0;
bool wasHandPresent = false;
int lastPotValue = -1;
bool yesNoSelection = false;

void syncWithNTP() {
  lcd.clear();
  lcd.print("Fetching NTP...");
  timeClient.setTimeOffset(timeZoneOffset * 3600);
  timeClient.forceUpdate();

  int hr24 = timeClient.getHours();
  currentMinute = timeClient.getMinutes();
  currentSecond = timeClient.getSeconds();

  if (hr24 >= 12) {
    isPM = true;
    currentHour = (hr24 == 12) ? 12 : hr24 - 12;
  } else {
    isPM = false;
    currentHour = (hr24 == 0) ? 12 : hr24;
  }
  delay(1000);
}

long getDistance() {
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);

  long duration = pulseIn(ECHO_PIN, HIGH, 30000);
  if (duration == 0) return 999;
  return duration * 0.034 / 2;
}

void printClock() {
  lcd.setCursor(0, 0);
  lcd.print("Time: UTC");
  if (timeZoneOffset >= 0) lcd.print("+");
  lcd.print(timeZoneOffset);
  lcd.print("   ");

  lcd.setCursor(0, 1);
  if (currentHour < 10) lcd.print("0");
  lcd.print(currentHour);
  lcd.print(":");
  if (currentMinute < 10) lcd.print("0");
  lcd.print(currentMinute);
  lcd.print(":");
  if (currentSecond < 10) lcd.print("0");
  lcd.print(currentSecond);
  lcd.print(isPM ? "PM" : "AM");
}

void setup() {
  Serial.begin(115200);
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);
  analogReadResolution(12);

  lcd.init();
  lcd.backlight();
  lcd.clear();
  lcd.print("Connecting WiFi");
  lcd.setCursor(0, 1);

  WiFi.begin(ssid, password);
  int retries = 0;
  while (WiFi.status() != WL_CONNECTED && retries < 20) {
    delay(500);
    lcd.print(".");
    retries++;
  }

  if (WiFi.status() == WL_CONNECTED) {
    lcd.clear();
    lcd.print("WiFi Connected!");
    timeClient.begin();
    syncWithNTP();
  } else {
    lcd.clear();
    lcd.print("WiFi Failed!");
    delay(2000);
    lcd.clear();
  }
}

void loop() {
  unsigned long currentMillis = millis();

  if (currentMillis - lastClockTick >= 1000) {
    lastClockTick = currentMillis;
    if (currentState == CLOCK_DISPLAY) {
      currentSecond++;
      if (currentSecond >= 60) {
        currentSecond = 0;
        currentMinute++;
        if (currentMinute >= 60) {
          currentMinute = 0;
          currentHour++;
          if (currentHour == 12) isPM = !isPM;
          if (currentHour > 12) currentHour = 1;
        }
      }
    }
  }

  long distance = getDistance();
  bool handPresent = (distance > 0 && distance < 12);
  int potValue = analogRead(POT_PIN);
  yesNoSelection = (potValue > 2047);

  if (handPresent && !wasHandPresent) {
    lastInteractionTime = currentMillis;
    lcd.clear();

    switch (currentState) {
      case CLOCK_DISPLAY: currentState = SET_TZ; break;
      case SET_TZ:        currentState = ASK_MANUAL; break;
      case ASK_MANUAL:
        if (yesNoSelection) {
          currentState = SET_HOUR;
        } else {
          lcd.print("Settings Saved!");
          delay(1000);
          syncWithNTP();
          currentState = CLOCK_DISPLAY;
        }
        break;
      case SET_HOUR:   currentState = SET_MINUTE; break;
      case SET_MINUTE: currentState = SET_AMPM; break;
      case SET_AMPM:   currentState = ASK_NTP; break;
      case ASK_NTP:
        lcd.print("Settings Saved!");
        delay(1000);
        if (yesNoSelection) syncWithNTP();
        currentState = CLOCK_DISPLAY;
        break;
    }
  }
  wasHandPresent = handPresent;

  if (currentState != CLOCK_DISPLAY) {
    if (currentMillis - lastInteractionTime > 5000) {
      lcd.clear();
      lcd.print("Settings Saved!");
      delay(1000);
      if (currentState == SET_TZ ||
          (currentState == ASK_MANUAL && !yesNoSelection) ||
          (currentState == ASK_NTP && yesNoSelection)) {
        syncWithNTP();
      }
      lcd.clear();
      currentState = CLOCK_DISPLAY;
      return;
    }

    if (abs(potValue - lastPotValue) > 50) {
      lastInteractionTime = currentMillis;
      lastPotValue = potValue;
    }

    lcd.setCursor(0, 0);
    switch (currentState) {
      case SET_TZ:
        lcd.print("CONFIG MODE:    ");
        timeZoneOffset = map(potValue, 0, 4095, -12, 14);
        lcd.setCursor(0, 1);
        lcd.print("Set TZ: UTC");
        if (timeZoneOffset >= 0) lcd.print("+");
        lcd.print(timeZoneOffset);
        lcd.print("   ");
        break;
      case ASK_MANUAL:
        lcd.print("Manual Setup?   ");
        lcd.setCursor(0, 1);
        lcd.print(yesNoSelection ? "-> YES          " : "-> NO           ");
        break;
      case SET_HOUR:
        lcd.print("CONFIG MODE:    ");
        currentHour = map(potValue, 0, 4095, 1, 12);
        lcd.setCursor(0, 1);
        lcd.print("Set Hour: ");
        if (currentHour < 10) lcd.print("0");
        lcd.print(currentHour);
        lcd.print("     ");
        break;
      case SET_MINUTE:
        lcd.print("CONFIG MODE:    ");
        currentMinute = map(potValue, 0, 4095, 0, 59);
        lcd.setCursor(0, 1);
        lcd.print("Set Min: ");
        if (currentMinute < 10) lcd.print("0");
        lcd.print(currentMinute);
        lcd.print("      ");
        break;
      case SET_AMPM:
        lcd.print("CONFIG MODE:    ");
        isPM = yesNoSelection;
        lcd.setCursor(0, 1);
        lcd.print("Set AM/PM: ");
        lcd.print(isPM ? "PM   " : "AM   ");
        break;
      case ASK_NTP:
        lcd.print("Sync NTP Clock? ");
        lcd.setCursor(0, 1);
        lcd.print(yesNoSelection ? "-> YES          " : "-> NO           ");
        break;
      default:
        break;
    }
  } else {
    printClock();
  }

  delay(100);
}