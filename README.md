#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>
#include <RTClib.h>

// -------- PIN CONFIGURATION --------

#define SDA_PIN 21
#define SCL_PIN 22

#define GREEN_LED 26
#define RED_LED 27
#define BUZZER 25

#define UP_BUTTON 18
#define DOWN_BUTTON 19
#define SELECT_BUTTON 23

// -------- OLED CONFIGURATION --------

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64
#define OLED_RESET -1

Adafruit_SSD1306 display(
  SCREEN_WIDTH,
  SCREEN_HEIGHT,
  &Wire,
  OLED_RESET
);

// -------- RTC CONFIGURATION --------

RTC_DS3231 rtc;

// -------- FOOD DETAILS --------

struct Food {
  const char* name;
  int year;
  int month;
  int day;
};

Food foods[] = {
  {"MILK", 2026, 12, 4},
  {"APPLE", 2026, 12, 5},
  {"RICE", 2026, 12, 6}
};

const int FOOD_COUNT = sizeof(foods) / sizeof(foods[0]);

// -------- VARIABLES --------

int selectedFood = 0;

bool alarmMuted = false;
bool buzzerState = false;

unsigned long lastBuzzerTime = 0;
unsigned long lastDisplayTime = 0;

const unsigned long debounceDelay = 40;

// -------- BUTTON STRUCTURE --------

struct Button {
  int pin;
  bool lastReading;
  bool stableState;
  unsigned long lastChange;
};

Button upButton = {UP_BUTTON, HIGH, HIGH, 0};
Button downButton = {DOWN_BUTTON, HIGH, HIGH, 0};
Button selectButton = {SELECT_BUTTON, HIGH, HIGH, 0};

// -------- BUTTON FUNCTION --------

bool buttonPressed(Button &button) {

  bool reading = digitalRead(button.pin);

  if (reading != button.lastReading) {
    button.lastChange = millis();
    button.lastReading = reading;
  }

  if (millis() - button.lastChange > debounceDelay) {

    if (reading != button.stableState) {

      button.stableState = reading;

      if (button.stableState == LOW) {
        return true;
      }
    }
  }

  return false;
}

// -------- EXPIRY DATE CALCULATION --------

int getRemainingDays(int index) {

  DateTime now = rtc.now();

  DateTime today(
    now.year(),
    now.month(),
    now.day()
  );

  DateTime expiry(
    foods[index].year,
    foods[index].month,
    foods[index].day
  );

  TimeSpan difference = expiry - today;

  return difference.days();
}

// -------- FOOD STATUS --------

const char* getFoodStatus(int days) {

  if (days < 0) {
    return "EXPIRED!";
  }

  else if (days <= 2) {
    return "USE SOON!";
  }

  else {
    return "FRESH";
  }
}

// -------- CHECK ALL FOOD ITEMS --------

bool warningExists() {

  for (int i = 0; i < FOOD_COUNT; i++) {

    if (getRemainingDays(i) <= 2) {
      return true;
    }
  }

  return false;
}

// -------- LED CONTROL --------

void updateLEDs() {

  bool warning = warningExists();

  digitalWrite(RED_LED, warning ? HIGH : LOW);
  digitalWrite(GREEN_LED, warning ? LOW : HIGH);
}

// -------- OLED DISPLAY --------

void showFood() {

  DateTime now = rtc.now();

  int days = getRemainingDays(selectedFood);

  display.clearDisplay();

  display.setTextColor(SSD1306_WHITE);
  display.setTextSize(1);

  display.setCursor(0, 0);
  display.println("SMART FRIDGE");

  display.drawLine(0, 11, 127, 11, SSD1306_WHITE);

  // Current date
  display.setCursor(0, 14);
  display.print("Date: ");

  if (now.day() < 10) display.print("0");
  display.print(now.day());
  display.print("/");

  if (now.month() < 10) display.print("0");
  display.print(now.month());
  display.print("/");
  display.println(now.year());

  // Food name
  display.setCursor(0, 25);
  display.print("Food: ");
  display.println(foods[selectedFood].name);

  // Expiry date
  display.setCursor(0, 36);
  display.print("Expiry: ");

  if (foods[selectedFood].day < 10) display.print("0");
  display.print(foods[selectedFood].day);
  display.print("/");

  if (foods[selectedFood].month < 10) display.print("0");
  display.print(foods[selectedFood].month);
  display.print("/");
  display.println(foods[selectedFood].year);

  // Remaining days
  display.setCursor(0, 47);
  display.print("Days left: ");
  display.println(days);

  // Status
  display.setCursor(0, 57);
  display.print("Status: ");
  display.print(getFoodStatus(days));

  display.display();
}

// -------- BUZZER ALERT --------

void updateBuzzer() {

  bool warning = warningExists();

  if (warning && !alarmMuted) {

    if (millis() - lastBuzzerTime >= 500) {

      buzzerState = !buzzerState;

      digitalWrite(
        BUZZER,
        buzzerState ? HIGH : LOW
      );

      lastBuzzerTime = millis();
    }

  } else {

    digitalWrite(BUZZER, LOW);
    buzzerState = false;
  }
}

// -------- BUTTON CONTROL --------

void updateButtons() {

  // UP button
  if (buttonPressed(upButton)) {

    selectedFood++;

    if (selectedFood >= FOOD_COUNT) {
      selectedFood = 0;
    }

    showFood();
  }

  // DOWN button
  if (buttonPressed(downButton)) {

    selectedFood--;

    if (selectedFood < 0) {
      selectedFood = FOOD_COUNT - 1;
    }

    showFood();
  }

  // SELECT button
  if (buttonPressed(selectButton)) {

    alarmMuted = !alarmMuted;

    buzzerState = false;
    digitalWrite(BUZZER, LOW);

    Serial.print("Buzzer mute: ");
    Serial.println(alarmMuted ? "ON" : "OFF");

    showFood();
  }
}

// -------- SETUP --------

void setup() {

  Serial.begin(115200);

  pinMode(GREEN_LED, OUTPUT);
  pinMode(RED_LED, OUTPUT);
  pinMode(BUZZER, OUTPUT);

  pinMode(UP_BUTTON, INPUT_PULLUP);
  pinMode(DOWN_BUTTON, INPUT_PULLUP);
  pinMode(SELECT_BUTTON, INPUT_PULLUP);

  digitalWrite(BUZZER, LOW);

  // Initialize I2C
  Wire.begin(SDA_PIN, SCL_PIN);

  // Initialize OLED
  if (!display.begin(
    SSD1306_SWITCHCAPVCC, 0x3C
  )) {

    Serial.println("OLED NOT FOUND!");
    while (true);
  }

  // Initialize RTC
  if (!rtc.begin()) {

    Serial.println("RTC NOT FOUND!");

    display.clearDisplay();
    display.setCursor(0, 20);
    display.setTextColor(SSD1306_WHITE);
    display.println("RTC NOT FOUND!");
    display.display();

    while (true);
  }

  // Set RTC time if battery was lost
  if (rtc.lostPower()) {

    rtc.adjust(
      DateTime(F(__DATE__), F(__TIME__))
    );

    Serial.println("RTC TIME UPDATED");
  }

  // Welcome screen
  display.clearDisplay();
  display.setTextColor(SSD1306_WHITE);
  display.setCursor(15, 20);

  display.println("SMART FRIDGE");

  display.setCursor(20, 35);
  display.println("SYSTEM READY");

  display.display();

  delay(2000);

  showFood();

  Serial.println("SMART FRIDGE STARTED");
}

// -------- MAIN LOOP --------

void loop() {

  updateButtons();

  updateLEDs();

  updateBuzzer();

  // Update display every second
  if (millis() - lastDisplayTime >= 1000) {

    showFood();

    lastDisplayTime = millis();
  }
}
